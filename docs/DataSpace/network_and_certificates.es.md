---
title: Red y certificados
---

## Introducción

Esta página explica cómo se accede por red a los servicios del espacio de datos y cómo un participante puede confiar en una credencial presentada por otro.

Hay **dos problemas de confianza distintos**, que se resuelven con dos mecanismos:

1. **Confianza en el transporte**: «¿estoy hablando realmente con `keycloak-avamet` y la conexión va cifrada?» Se resuelve con **DNS público + Let's Encrypt**.
2. **Confianza en la credencial**: «¿emitió `avamet` esta credencial verificable y *tiene permiso* para hacerlo?» Se resuelve con **documentos DID + el Trusted Issuers Registry**. Es una capa por encima de la confianza en el transporte, no la sustituye.

## Dominios públicos

Los servicios del espacio de datos se publican sobre HTTPS y siguen el patrón `<componente>-<participante>.pgtec-vrain-dataspace.eu`:

| Componente | Ejemplo de host |
|---|---|
| Keycloak (emisor de credenciales) | `keycloak-avamet.pgtec-vrain-dataspace.eu` |
| Verificador | `verifier-avamet.pgtec-vrain-dataspace.eu` |
| Documento DID | `avamet.pgtec-vrain-dataspace.eu` |
| Pasarela APISIX | `apisix-avamet.pgtec-vrain-dataspace.eu` |
| Trust Anchor (Trusted Issuers Registry) | `tir.citcom-vrain-dataspace.eu` |

Cada host público tiene su propio certificado de Let's Encrypt, emitido y renovado automáticamente. Toda petición de datos pasa por la pasarela APISIX del proveedor, donde se comprueba contra una credencial verificable y una política ODRL ([Control de acceso](access_control.md)).

## Claves de firma

Además de los certificados HTTPS, cada participante tiene sus propias **claves de firma**: una para firmar las credenciales que emite, cuya parte pública se publica en su documento DID, y otra para su verificador. Son independientes de los certificados que protegen las conexiones web.

## ¿Cómo confía un servicio en la credencial de otro?

Ningún servicio lleva fijado ni importa el certificado de otro participante. La confianza se establece en tiempo de ejecución con dos comprobaciones independientes.

**Paso 1: ¿es realmente `avamet` quien habla? (confianza en el transporte).** Para comprobar una credencial emitida por AVAMET, el verificador resuelve su documento DID:

```
GET https://avamet.pgtec-vrain-dataspace.eu/.well-known/did.json
```

Se sirve sobre HTTPS estándar.

**Paso 2: ¿es válida la firma y puede firmar ese emisor? (confianza en la credencial).** El documento DID contiene la **clave pública** de AVAMET; el verificador comprueba con ella la firma de la credencial (una verificación de firma JWT, independiente de TLS). Una firma válida no basta, porque cualquiera podría desplegar un Keycloak que dijera ser «avamet», así que la última comprobación se hace contra el **Trusted Issuers Registry** en `tir.citcom-vrain-dataspace.eu`: qué DID están registrados y qué tipos de credencial puede emitir cada uno.

```
 verifier                                          AVAMET
 ────────                                         ────────
 1. GET https://avamet.<domain>/.well-known/did.json  ──►   serves did.json (public key only)
 2. verify the VC signature with that public key
 3. ask the Trusted Issuers Registry: is this DID a trusted issuer?
 4. accept the credential only if 2 and 3 both pass
```

La confianza en el transporte garantiza que hablas con quien crees; la confianza en la credencial garantiza que ese participante está autorizado a afirmar lo que afirma.

## Páginas relacionadas

- [Identidades y credenciales](identities_and_credentials.md) y [DID](did.md).
- [Control de acceso](access_control.md): qué hace el verificador con la credencial una vez que confía en ella.
- [Operación](operations.md): qué revisar cuando falla el acceso.
