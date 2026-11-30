---
title: Cartera custodiada
---

## Introducción

Una cartera de credenciales verificables en el móvil es la forma estándar de entrar en el espacio de datos, pero muchos usuarios potenciales (empleados públicos, ciudadanos) no la tendrán. La **cartera custodiada** permite entrar con el **certificado digital** que ya tienen (FNMT, DNIe, ACCV). La cartera guarda la credencial en nombre de la persona y la presenta al verificador del servicio.

El Marketplace y los portales de servicios como TETIS, Water4Cast, Hidris y Nowcast ofrecen ambos modos: cartera (código QR) y certificado digital.

## Tu cartera

La cartera custodiada está en [wallet.pgtec-vrain-dataspace.eu](https://wallet.pgtec-vrain-dataspace.eu/). Tras identificarte con tu certificado, ves tus credenciales, puedes renovarlas y pedir otras nuevas a una organización. Los datos personales de la captura están difuminados:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/custodial_wallet.png" alt="Cartera custodiada con las credenciales de un usuario" width="627" height="auto">
</div>

## Cómo funciona

1. El usuario abre el acceso del servicio y elige **certificado digital**.
2. El navegador hace TLS mutuo con el ingress de la cartera y el usuario selecciona su certificado. El ingress lo valida contra las autoridades de certificación de confianza (FNMT, ACCV) y pasa el resultado a la cartera.
3. La cartera identifica a la persona (por el identificador fiscal, `nif`) y le deriva un `did:key`.
4. La cartera inicia sesión en el **Keycloak del participante emisor** con el certificado (flujo X.509) y pide la credencial mediante **OID4VCI**.
5. La cartera lee lo que pide el verificador del servicio (consulta DCQL: `LegalPersonCredential`, `ServiceCredential` o `MachineCredential`) y lo presenta mediante **OID4VP**.
6. El verificador lo valida como cualquier otra credencial y el usuario queda dentro.

```
 Browser (certificate) ──mTLS──► Custodial wallet ──X.509 login──► Issuer's Keycloak (OID4VCI)
                                        │
                                        └── OID4VP ──► Verifier of the service ──► token ──► Service
```

## Qué participante emite

El participante emisor es aquel donde la persona está registrada con su `nif`: por ejemplo AVAMET o IIAMA, cuyo Keycloak acepta el acceso X.509. La cartera **descubre los emisores dinámicamente**: lee el Trust Anchor, toma los participantes registrados y usa aquellos cuyo Keycloak publica un cliente para la cartera. Si hay varios emisores posibles, prueba cada uno y usa aquel donde existe la persona. La credencial emitida es de confianza porque su emisor está registrado en el TIR ([Control de acceso](access_control.md)).

## Activarlo en un participante

El acceso X.509 forma parte del módulo del conector (`test_dsc_v10`, variable `enable_x509_login`). Al activarlo, el Keycloak del participante recibe:

- el proveedor de certificados X.509 de nginx y el almacén de confianza con las autoridades FNMT/ACCV,
- el flujo de acceso X.509, el cliente para la cartera y el atributo `nif` en los usuarios,
- un secreto de Kubernetes con las credenciales de cliente que lee la cartera.

En un realm ya existente la importación no cambia nada (el realm solo se importa en la primera instalación), así que para los cambios en caliente un script configura el realm en ejecución y asigna las credenciales a los usuarios. Las personas autorizadas a entrar así se definen por participante (lista de usuarios con su `nif`).

## Estado actual y límites

- El flujo se ha verificado de extremo a extremo con un certificado de pruebas y con certificados reales contra el acceso del Marketplace.
- Se puede emitir `ServiceCredential` y `MachineCredential` además de `LegalPersonCredential`.
- La cartera accede actualmente al Keycloak emisor con direcciones internas del clúster y lee su secreto de cliente por la API de Kubernetes, lo que funciona porque todos los participantes comparten clúster. Los participantes en otros clústeres requerirían resolver el emisor por sus metadatos publicados (`did:web` → `/.well-known/openid-credential-issuer`) e intercambiar el secreto fuera de banda.

## Páginas relacionadas

- [Obtener credenciales](keycloak.md): emitir credenciales en Keycloak y usar una cartera móvil.
- [Identidades y credenciales](identities_and_credentials.md).
- [Red y certificados](network_and_certificates.md).
