## Introduction

This page describes how to perform a Machine-to-Machine (M2M) data transaction from a terminal using Verifiable Credentials (VCs): a user of a consumer organisation obtains a credential, presents it to a data provider and requests data through the provider's APISIX gateway.

The page [Decentralized identifiers](did.md) gives a practical introduction to DIDs, which are the basis of this process.

!!! info "Only for organisations"

    This walk-through uses a `MachineCredential`, issued by the Keycloak of an organisation with a connector. If you are joining as a person, see [how to join as a citizen](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania).

## Components

The components that take part in the transaction are:

- VCs: Verifiable Credentials
- DIDs: Decentralized Identifiers used to represent identities in a portable and cryptographically verifiable way.
- VPs: Verifiable Presentations
- Keycloak: identity management tool of the **consumer** organisation, which issues the credential.
- Verifier: component of the **provider's** connector that validates the presentation and returns an access token.
- Context Broker: service that stores data with context using the [NGSI-LD](https://es.wikipedia.org/wiki/NGSI-LD) protocol.
- APISIX: API Gateway of the provider, which checks every request before it reaches a service.

The examples request AVAMET weather observations with a credential issued by the Keycloak of AVAMET. Replace the hostnames to use another consumer or provider:

| Role | Address |
|---|---|
| Issuer (consumer's Keycloak) | `https://keycloak-<consumer>.pgtec-vrain-dataspace.eu` |
| Verifier (provider) | `https://verifier-<provider>.pgtec-vrain-dataspace.eu` |
| Data (provider) | `https://apisix-<provider>.pgtec-vrain-dataspace.eu` |

## Before you start

1. Your organisation is a member of the data space and has its own connector ([Onboarding](../getting_started/onboarding.md)).
2. If the provider is another organisation, yours has acquired the data offer in the [Marketplace](https://marketplace.pgtec-vrain-dataspace.eu) and the order is `completed` ([guide](https://marketplace.pgtec-vrain-dataspace.eu/guides?g=consume)).
3. You have a user in the `provider` realm of your Keycloak that can request the `MachineCredential` and has the role required by the offer (for the weather data offers, `clearence1`).
4. Your terminal has `curl`, `jq`, `openssl`, Docker and Python 3 with the `cryptography` library.

## Data transaction guide

### 0º: DID of the holder

The credential is bound to a key that only you have. Create it, with its `did:key`, in the `wallet-identity` folder ([more about DIDs](did.md)):

```bash
mkdir wallet-identity
chmod o+rw wallet-identity
docker run --rm -v "$(pwd)/wallet-identity:/cert" quay.io/wi_stefan/did-helper:0.1.1
sudo chown -R "$(id -u):$(id -g)" wallet-identity
```

### 1º: VC creation

Save this script as `get_credential.sh`. It logs in to Keycloak, creates a credential offer and requests the credential:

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

And run it:

```bash
chmod +x get_credential.sh
./get_credential.sh -u <user>
```

The credential is saved in `wallet-identity/vc.jwt`. It can be used again until it expires.

### 2º: Creation of the VP and the access token

Save this script as `get_access_token.sh`. It signs a Verifiable Presentation with your key and exchanges it at the provider's verifier:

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

And run it:

```bash
chmod +x get_access_token.sh
./get_access_token.sh
```

In this case, the steps taken are:

1. The presentation is created with the credential and your `did:key`.
2. It is signed with your private key.
3. It is sent to the verifier of the provider.
4. The verifier checks the signature, the issuer (registered in the Trust Anchor and in the provider's trusted list) and the credential type.
5. If everything is correct, the verifier returns a short-lived access token.

### 3º: Access to Broker data (Orion-LD)

With the access token, data can be requested from the Orion-LD broker of the provider through APISIX, which only lets the request through if the token is valid and an ODRL policy allows it.

#### 3.1º: Invalid query

Without a valid token APISIX answers `401 Authorization Required`:

```bash
curl -i -G 'https://apisix-avamet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities' \
  -H 'Authorization: Bearer 1234' \
  --data-urlencode 'type=WeatherStation'
```

#### 3.2º: Valid query

```bash
curl -G 'https://apisix-avamet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities' \
  -H "Authorization: Bearer $(cat wallet-identity/access_token.jwt)" \
  -H 'Accept: application/ld+json' \
  -H 'Link: <https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.8.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"' \
  --data-urlencode 'type=WeatherStation' \
  --data-urlencode 'attrs=precipitation,temperature,latitude,longitude' \
  --data-urlencode 'limit=1' | jq
```

The answer is as follows:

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

#### 3.3º: Historical data (Mintaka)

Historical series are requested to `/temporal/entities` on the same gateway. Note that this endpoint uses the core context without version. This example asks for the precipitation of one station during one hour:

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

If the access is rejected, see [Operations](operations.md).

## License

Distributed under the AGPL-3.0 License. See `LICENSE` for more information.

<!-- CONTACT -->

## Contact

Project Link: [https://github.com/PGTEC-VRAIN](https://github.com/PGTEC-VRAIN)
