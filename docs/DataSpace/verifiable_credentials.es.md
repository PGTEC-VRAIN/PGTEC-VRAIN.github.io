## Introducción

Esta página describe cómo realizar desde un terminal una transacción de datos máquina a máquina (M2M) con credenciales verificables (VC): un usuario de una organización consumidora obtiene una credencial, la presenta a un proveedor de datos y pide datos a través de su pasarela APISIX.

La página [Identificadores descentralizados](did.md) es una introducción práctica a los DID, que son la base de este proceso.

!!! info "Solo para organizaciones"

    Este recorrido usa una `MachineCredential`, emitida por el Keycloak de una organización con conector. Si te unes como persona, consulta [cómo unirse como ciudadano](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania).

## Componentes

En la transacción intervienen:

- VC: credenciales verificables
- DID: identificadores descentralizados, que representan identidades de forma portable y verificable criptográficamente.
- VP: presentaciones verificables
- Keycloak: gestor de identidades de la organización **consumidora**, que emite la credencial.
- Verificador: componente del conector del **proveedor** que valida la presentación y devuelve un token de acceso.
- Context Broker: servicio que guarda datos con contexto mediante el protocolo [NGSI-LD](https://es.wikipedia.org/wiki/NGSI-LD).
- APISIX: pasarela de API del proveedor, que comprueba cada petición antes de que llegue a un servicio.

Los ejemplos piden observaciones meteorológicas de AVAMET con una credencial emitida por el Keycloak de AVAMET. Sustituye los nombres de host para usar otro consumidor o proveedor:

| Papel | Dirección |
|---|---|
| Emisor (Keycloak del consumidor) | `https://keycloak-<consumidor>.pgtec-vrain-dataspace.eu` |
| Verificador (proveedor) | `https://verifier-<proveedor>.pgtec-vrain-dataspace.eu` |
| Datos (proveedor) | `https://apisix-<proveedor>.pgtec-vrain-dataspace.eu` |

## Antes de empezar

1. Tu organización es miembro del espacio de datos y tiene su propio conector ([Alta en el espacio de datos](../getting_started/onboarding.md)).
2. Si el proveedor es otra organización, la tuya ha adquirido la oferta de datos en el [Marketplace](https://marketplace.pgtec-vrain-dataspace.eu) y el pedido está en `completed` ([guía](https://marketplace.pgtec-vrain-dataspace.eu/guides?g=consume)).
3. Tienes un usuario en el realm `provider` de tu Keycloak que puede pedir la `MachineCredential` y tiene el rol que exige la oferta (en las ofertas de datos meteorológicos, `clearence1`).
4. Tu terminal tiene `curl`, `jq`, `openssl`, Docker y Python 3 con la biblioteca `cryptography`.

## Guía de la transacción de datos

### 0º: DID del titular

La credencial se vincula a una clave que solo tienes tú. Créala, con su `did:key`, en la carpeta `wallet-identity` ([más sobre los DID](did.md)):

```bash
mkdir wallet-identity
chmod o+rw wallet-identity
docker run --rm -v "$(pwd)/wallet-identity:/cert" quay.io/wi_stefan/did-helper:0.1.1
sudo chown -R "$(id -u):$(id -g)" wallet-identity
```

### 1º: Creación de la VC

Guarda este script como `get_credential.sh`. Inicia sesión en Keycloak, crea una oferta de credencial y pide la credencial:

```bash
#!/bin/bash
# Usage: ./get_credential.sh -u <user> [-k keycloak_url] [-w wallet_dir]
# The password is asked on the keyboard.
KC_URL="https://keycloak-avamet.pgtec-vrain-dataspace.eu"
REALM="provider"
CRED_ID="MachineCredential"
WALLET="./wallet-identity"
USERNAME=""

while getopts "u:k:w:" opt; do
  case $opt in
    u) USERNAME="$OPTARG" ;;
    k) KC_URL="${OPTARG%/}" ;;
    w) WALLET="$OPTARG" ;;
    *) sed -n '2,3p' "$0"; exit 1 ;;
  esac
done
die() { echo "Error: $1" >&2; exit 1; }
[ -n "$USERNAME" ] || die "missing -u <user>"
[ -f "$WALLET/private-key.pem" ] || die "no key in $WALLET (see step 0)"
read -r -s -p "Password of $USERNAME: " KC_PASSWORD; echo >&2

# 1. Login
login=$(curl -s -X POST "$KC_URL/realms/$REALM/protocol/openid-connect/token" \
  --data-urlencode "grant_type=password" --data-urlencode "client_id=account-console" \
  --data-urlencode "username=$USERNAME" --data-urlencode "password@-" \
  --data-urlencode "scope=openid" < <(printf '%s' "$KC_PASSWORD"))
unset KC_PASSWORD
user_token=$(echo "$login" | jq -r '.access_token // empty')
[ -n "$user_token" ] || die "login failed: $(echo "$login" | jq -r '.error_description // .')"

# 2. Credential offer (OID4VCI, pre-authorized code)
offer_uri=$(curl -s -G "$KC_URL/realms/$REALM/protocol/oid4vc/create-credential-offer" \
  --data-urlencode "credential_configuration_id=$CRED_ID" \
  -d type=uri -d pre_authorized=true -d pre-authorized=true \
  --data-urlencode "username=$USERNAME" \
  -H "Authorization: Bearer $user_token")
[ -n "$(echo "$offer_uri" | jq -r '.issuer // empty')" ] || die "invalid offer: $offer_uri"
offer=$(curl -s "$(echo "$offer_uri" | jq -r '"\(.issuer | rtrimstr("/"))/\(.nonce)"')" \
  -H "Authorization: Bearer $user_token")
code=$(echo "$offer" | jq -r '.grants."urn:ietf:params:oauth:grant-type:pre-authorized_code"."pre-authorized_code" // empty')
[ -n "$code" ] || die "no pre-authorized code: $offer"

# 3. Token to request the credential
issuance=$(curl -s -X POST "$KC_URL/realms/$REALM/protocol/openid-connect/token" \
  --data-urlencode "grant_type=urn:ietf:params:oauth:grant-type:pre-authorized_code" \
  --data-urlencode "pre-authorized_code=$code")
issuance_token=$(echo "$issuance" | jq -r '.access_token // empty')
[ -n "$issuance_token" ] || die "no issuance token: $issuance"
identifier=$(echo "$issuance" | jq -r '.authorization_details[0].credential_identifiers[0] // empty')
[ -n "$identifier" ] || identifier=$(echo "$code" | cut -d. -f2 | tr '_-' '/+' | base64 -d 2>/dev/null \
  | jq -r '.context.authorization_details[0].credential_identifiers[0] // empty')
[ -n "$identifier" ] || identifier="$CRED_ID"

# 4. Proof of possession of the key
c_nonce=$(curl -s -X POST "$KC_URL/realms/$REALM/protocol/oid4vc/nonce" | jq -r '.c_nonce // empty')
proof=$(python3 -I - "$WALLET/private-key.pem" "$KC_URL/realms/$REALM" "$c_nonce" <<'PY'
import sys,json,time,base64
from cryptography.hazmat.primitives import hashes,serialization
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives.asymmetric.utils import decode_dss_signature
b=lambda d:base64.urlsafe_b64encode(d).rstrip(b"=").decode()
k=serialization.load_pem_private_key(open(sys.argv[1],"rb").read(),None)
n=k.public_key().public_numbers()
jwk={"kty":"EC","crv":"P-256","x":b(n.x.to_bytes(32,"big")),"y":b(n.y.to_bytes(32,"big"))}
h=b(json.dumps({"alg":"ES256","typ":"openid4vci-proof+jwt","jwk":jwk}).encode())
p=b(json.dumps({"aud":sys.argv[2],"iat":int(time.time()),"nonce":sys.argv[3]}).encode())
r,s=decode_dss_signature(k.sign(f"{h}.{p}".encode(),ec.ECDSA(hashes.SHA256())))
print(f"{h}.{p}."+b(r.to_bytes(32,"big")+s.to_bytes(32,"big")))
PY
)

# 5. Verifiable Credential
response=$(curl -s -X POST "$KC_URL/realms/$REALM/protocol/oid4vc/credential" \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $issuance_token" \
  --data "{\"credential_identifier\":\"$identifier\",\"proofs\":{\"jwt\":[\"$proof\"]}}")
credential=$(echo "$response" | jq -r '.credentials[0].credential // .credential // empty')
[ -n "$credential" ] || die "no credential: $response"
echo "$credential" > "$WALLET/vc.jwt"
echo "Credential saved to $WALLET/vc.jwt" >&2
```

Y ejecútalo:

```bash
chmod +x get_credential.sh
./get_credential.sh -u <user>
```

La credencial se guarda en `wallet-identity/vc.jwt` y se puede reutilizar hasta que caduque.

### 2º: Creación de la VP y del token de acceso

Guarda este script como `get_access_token.sh`. Firma una presentación verificable con tu clave y la canjea en el verificador del proveedor:

```bash
#!/bin/bash
# Usage: ./get_access_token.sh [-V verifier_url] [-w wallet_dir] [-o token_file]
VERIFIER="https://verifier-avamet.pgtec-vrain-dataspace.eu/services/machine-id"
SCOPE="operator1"
WALLET="./wallet-identity"
OUTPUT=""

while getopts "V:w:o:" opt; do
  case $opt in
    V) VERIFIER="$OPTARG" ;;
    w) WALLET="$OPTARG" ;;
    o) OUTPUT="$OPTARG" ;;
    *) sed -n '2p' "$0"; exit 1 ;;
  esac
done
[ -n "$OUTPUT" ] || OUTPUT="$WALLET/access_token.jwt"
die() { echo "Error: $1" >&2; exit 1; }
b64url() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }

[ -f "$WALLET/vc.jwt" ] || die "no credential in $WALLET (see step 1)"
credential=$(tr -d '[:space:]' < "$WALLET/vc.jwt")
holder=$(jq -r .id "$WALLET/did.json")

token_endpoint=$(curl -s "$VERIFIER/.well-known/openid-configuration" | jq -r '.token_endpoint // empty')
[ -n "$token_endpoint" ] || die "the verifier did not answer"

# 1. Verifiable Presentation
vp=$(jq -n --arg vc "$credential" --arg holder "$holder" '{
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "type": ["VerifiablePresentation"],
  "verifiableCredential": [$vc],
  "holder": $holder }')

# 2. Signature (ES256 needs the raw R||S signature, openssl returns DER)
header=$(printf '{"alg":"ES256","typ":"JWT","kid":"%s"}' "$holder" | b64url)
payload=$(printf '{"iss":"%s","sub":"%s","vp":%s}' "$holder" "$holder" "$vp" | b64url)
signature=$(printf '%s' "$header.$payload" | openssl dgst -sha256 -binary -sign "$WALLET/private-key.pem" \
  | python3 -I -c 'import sys;from cryptography.hazmat.primitives.asymmetric.utils import decode_dss_signature as d;r,s=d(sys.stdin.buffer.read());sys.stdout.buffer.write(r.to_bytes(32,"big")+s.to_bytes(32,"big"))' \
  | b64url)

# 3. Access token
response=$(curl -s -X POST "$token_endpoint" \
  --data-urlencode "grant_type=vp_token" \
  --data-urlencode "client_id=account-console" \
  --data-urlencode "vp_token=$header.$payload.$signature" \
  --data-urlencode "scope=$SCOPE")
token=$(echo "$response" | jq -r '.access_token // empty')
[ -n "$token" ] || die "rejected by the verifier: $response"
(umask 077; echo "$token" > "$OUTPUT")
echo "Access token saved to $OUTPUT" >&2
```

Y ejecútalo:

```bash
chmod +x get_access_token.sh
./get_access_token.sh
```

En este caso los pasos son:

1. Se crea la presentación con la credencial y tu `did:key`.
2. Se firma con tu clave privada.
3. Se envía al verificador del proveedor.
4. El verificador comprueba la firma, el emisor (registrado en el Trust Anchor y en la lista de confianza del proveedor) y el tipo de credencial.
5. Si todo es correcto, el verificador devuelve un token de acceso de corta duración.

### 3º: Acceso a los datos del broker (Orion-LD)

Con el token de acceso se pueden pedir datos al broker Orion-LD del proveedor a través de APISIX, que solo deja pasar la petición si el token es válido y una política ODRL la permite.

#### 3.1º: Consulta no válida

Sin un token válido, APISIX responde `401 Authorization Required`:

```bash
curl -i -G 'https://apisix-avamet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities' \
  -H 'Authorization: Bearer 1234' \
  --data-urlencode 'type=WeatherStation'
```

#### 3.2º: Consulta válida

```bash
curl -G 'https://apisix-avamet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities' \
  -H "Authorization: Bearer $(cat wallet-identity/access_token.jwt)" \
  -H 'Accept: application/ld+json' \
  -H 'Link: <https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.8.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"' \
  --data-urlencode 'type=WeatherStation' \
  --data-urlencode 'attrs=precipitation,temperature,latitude,longitude' \
  --data-urlencode 'limit=1' | jq
```

La respuesta es la siguiente:

```json
[
  {
    "@context": "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.8.jsonld",
    "id": "urn:ngsi-ld:WeatherObserved:AVAMET:c11m148e01",
    "type": "WeatherStation",
    "latitude": {
      "type": "Property",
      "value": 39.498399,
      "observedAt": "2026-11-26T19:30:00.000Z"
    },
    "longitude": {
      "type": "Property",
      "value": -0.59539,
      "observedAt": "2026-11-26T19:30:00.000Z"
    },
    "precipitation": {
      "type": "Property",
      "value": 0,
      "unitCode": "l/m2",
      "observedAt": "2026-11-26T19:30:00.000Z"
    },
    "temperature": {
      "type": "Property",
      "value": 10.3,
      "unitCode": "CEL",
      "observedAt": "2026-11-26T19:30:00.000Z"
    }
  }
]
```

#### 3.3º: Datos históricos (Mintaka)

Las series históricas se piden en `/temporal/entities` en la misma pasarela. Este endpoint usa el contexto básico sin versión. El ejemplo pide la precipitación de una estación durante una hora:

```bash
curl -G 'https://apisix-avamet.pgtec-vrain-dataspace.eu/temporal/entities' \
  -H "Authorization: Bearer $(cat wallet-identity/access_token.jwt)" \
  -H 'Accept: application/ld+json' \
  -H 'Link: <https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"' \
  --data-urlencode 'type=WeatherStation' \
  --data-urlencode 'id=urn:ngsi-ld:WeatherObserved:AVAMET:c11m148e01' \
  --data-urlencode 'timerel=between' \
  --data-urlencode 'timeAt=2026-11-26T18:00:00Z' \
  --data-urlencode 'endTimeAt=2026-11-26T19:00:00Z' \
  --data-urlencode 'attrs=precipitation' | jq
```

Si se rechaza el acceso, consulta [Operación](operations.md).

## Licencia

Distribuido bajo la licencia AGPL-3.0. Consulta `LICENSE` para más información.

<!-- CONTACT -->

## Contacto

Enlace del proyecto: [https://github.com/PGTEC-VRAIN](https://github.com/PGTEC-VRAIN)
