---
title: Keycloak y Lissi Wallet
---

## Introducción

Esta sección describe cómo obtener credenciales verificables en el espacio de datos de PGTEC. En el proceso intervienen dos componentes principales:

- **Keycloak**: servicio de gestión de usuarios donde se generan las credenciales verificables mediante el plugin [OID4VC](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) (OpenID for Verifiable Credential Issuance).
- **Lissi Wallet**: la aplicación [Lissi Wallet](https://www.lissi.id/), que guarda y gestiona las credenciales verificables en el dispositivo del usuario.

!!! tip "¿Eres ciudadano?"

    No necesitas acceder al Keycloak de ningún participante. Solicita tu credencial siguiendo [cómo unirse como ciudadano](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania).

## Componentes

- **Keycloak**: solución de gestión de identidades y accesos de código abierto que, con la extensión del protocolo OID4VC, actúa como emisor de credenciales del espacio de datos. Cada participante tiene su propia instancia de Keycloak para sus usuarios.

- **Lissi Wallet**: aplicación móvil para iOS y Android que permite recibir, guardar y presentar credenciales verificables de forma segura y estandarizada.

## Proceso de emisión de credenciales

Los pasos siguientes describen cómo un participante obtiene una credencial verificable con Keycloak y la guarda en una cartera. El ejemplo usa **VRAIN** como participante y [Lissi Wallet](https://www.lissi.id/) en el móvil (los datos personales de las capturas están difuminados).

### 1º: Acceder a Keycloak y seleccionar el realm

El primer paso es acceder a la instancia de Keycloak del participante. En el caso de VRAIN está disponible en [https://keycloak-vrain.pgtec-vrain-dataspace.eu/](https://keycloak-vrain.pgtec-vrain-dataspace.eu/). Entra con la cuenta de administrador, abre **Manage realms** en el menú lateral y selecciona el realm **provider**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/keycloak_realm.png" alt="Página Manage realms de Keycloak con el realm provider" width="700" height="auto">
</div>

### 2º: Acceder al usuario y suplantarlo

El responsable del Keycloak de la organización crea cada usuario con un nombre de usuario y una contraseña, y se los entrega.

Dentro del realm provider, ve a la sección **Users** del menú lateral y selecciona el usuario para el que hay que emitir la credencial:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/keycloak_users.png" alt="Lista de usuarios de Keycloak" width="700" height="auto">
</div>

Para actuar en nombre de ese usuario, abre el menú **Action** en la esquina superior derecha de sus detalles, pulsa **Impersonate** y confirma. La consola de cuenta del usuario se abre en una pestaña nueva:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/keycloak_impersonate.png" alt="Confirmación de suplantación de usuario en Keycloak" width="700" height="auto">
</div>

### 3º: Emitir la credencial y escanearla con la cartera

En la consola de cuenta, ve a la sección **Verifiable Credentials**, que lista las credenciales disponibles para el usuario. Pulsa **Issue to Wallet** junto a la que necesites:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/keycloak_credential_list.png" alt="Lista de credenciales en la consola de cuenta de Keycloak" width="700" height="auto">
</div>

Keycloak te pide volver a autenticarte con la contraseña del usuario, la que entregó el responsable del Keycloak de la organización. Después muestra un código QR que hay que escanear con la cartera. Si la cartera está en el mismo dispositivo, abre el enlace **Offer URL** (el código QR de la imagen está difuminado a propósito):

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/keycloak_credential.png" alt="Oferta de credencial de Keycloak con su código QR" width="450" height="auto">
</div>

Para añadir la credencial, abre Lissi Wallet y pulsa el botón del **código QR** en la esquina inferior derecha:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/wallet_lissi_home.jpeg" alt="Pantalla principal de Lissi con el botón del código QR" width="300" height="auto">
</div>

Escanea el código QR que muestra Keycloak y confirma la oferta de credencial. La credencial verificable queda guardada en la cartera. De vuelta en Keycloak, pulsa **Continue**.

Toca la credencial en la cartera para ver sus detalles: tipo, emisor, fechas de validez, datos del usuario y roles. El ejemplo siguiente es una `LegalPersonCredential` emitida por el Keycloak de **AVAMET**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/wallet_lissi_credential.jpeg" alt="Detalle de la credencial en Lissi: tipo, emisor y validez" width="300" height="auto">
<img src="../../../assets/images/dataspace/wallet_lissi_roles.jpeg" alt="Detalle de la credencial en Lissi: datos del usuario y roles" width="300" height="auto">
</div>

!!! note "Conector FIWARE 10.x"

    Las capturas de esta sección corresponden al conector **10.x** que ejecuta el espacio de datos. Esta versión mejora la capa de carteras, con soporte para carteras como [Lissi Wallet](https://www.lissi.id/), mejor experiencia en iOS y Android y mayor cumplimiento de estándares.

!!! tip "¿No tienes cartera móvil?"

    Quien tiene certificado digital (FNMT, DNIe, ACCV) no necesita llevar la credencial en el móvil: la [cartera custodiada](custodial_wallet.md) la emite y la presenta por él al iniciar sesión.

## ¿Qué credencial debo pedir?

| Quiero... | Credencial |
|---|---|
| Entrar en el Marketplace como organización | `LegalPersonCredential` |
| Usar un cuadro de mando o una aplicación de un proveedor | `ServiceCredential` con el rol de la oferta (por ejemplo `tetis_user`) |
| Llamar a una API desde un programa | `MachineCredential` |

Los roles que lleva una credencial dependen de lo que la organización ha adquirido en el Marketplace y de los roles asignados al usuario en el realm. Consulta [Control de acceso](access_control.md).
