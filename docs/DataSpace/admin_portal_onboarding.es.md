---
title: Alta de participantes
---

## Introducción

Esta sección describe los pasos que deben seguir los administradores del espacio de datos para crear usuarios en el servicio de gestión de usuarios, que en el espacio de datos es Keycloak:

### 1. Acceso al portal de administración

El primer paso es acceder al [portal de administración](https://keycloak-onboarding.pgtec-vrain-dataspace.eu).

### 2. Acceso a Keycloak

Para entrar en Keycloak hacen falta las credenciales de administrador. En el espacio de datos de PGTEC se guardan en un secreto de Kubernetes (*issuance-secret*) en el namespace donde se ejecuta el Keycloak del portal. Lee el secreto con `kubectl` desde la máquina de administración; no lo compartas ni lo copies en documentos o chats. Con ellas puedes iniciar sesión.

Dentro de Keycloak, el primer paso es seleccionar el realm de los administradores del portal (el realm *admin*). Un realm es un espacio de nombres que agrupa usuarios, roles y clientes de forma aislada. La imagen muestra esta acción:


<div style="text-align: center;">
<img src="../../../assets/images/admin/realm.png" alt="Keycloak de administración" width="700" height="auto">
</div>


### 3. Creación de usuarios en Keycloak

En el realm de los usuarios del portal (*onboarding*), el siguiente paso es ir al menú lateral y seleccionar *Users*. Aquí se crean los usuarios con los que un administrador podrá entrar en el portal de administración de Onboarding para aprobar o rechazar solicitudes de acceso al espacio de datos.

Para ello, pulsa el botón *Add User*, arriba a la derecha. La captura muestra el menú lateral con el botón *Users* y el botón *Add User*:

<div style="text-align: center;">
<img src="../../../assets/images/admin/add_user.png" alt="Usuarios de Keycloak" width="700" height="auto">
</div>

Tras pulsar *Add User*, rellena los campos necesarios para crear el usuario, entre ellos el nombre de usuario y el correo, como muestra la imagen:

<div style="text-align: center;">
<img src="../../../assets/images/admin/creating_user.png" alt="Creación de un usuario" width="700" height="auto">
</div>

Una vez creado el usuario, hay que crearle una contraseña en la sección *Credentials* del menú superior:

<div style="text-align: center;">
<img src="../../../assets/images/admin/credentials_user.png" alt="Credenciales del usuario" width="700" height="auto">
</div>

Para que la contraseña no caduque, se puede desactivar la opción *Temporary*. Con esto se obtienen las credenciales para entrar en el portal de Onboarding como administrador y analizar las solicitudes de acceso al ecosistema.

### 4. Acceso al portal de administración como usuario

Para entrar en el portal de administración como usuario, primero hay que acceder al portal de Onboarding. Desde él se llega al portal de administración con el enlace *Administration* al pie de la página, como muestra la imagen:

<div style="text-align: center;">
<img src="../../../assets/images/admin/portal_admin_onboarding.png" alt="Enlace Administration al pie del portal de Onboarding" width="700" height="auto">
</div>

Es importante recalcar que este enlace accede al portal de administración como usuario, ya que entra directamente en el realm *onboarding* y no en el realm de administración *admin*. Por tanto, desde este enlace no se puede iniciar sesión como administrador: para ello hay que acceder directamente al portal de administración.

Por último, tras iniciar sesión con el usuario y la contraseña recién creados, se ven las solicitudes de alta, que se pueden filtrar por estado y revisar (los correos de la imagen son ficticios):

<div style="text-align: center;">
<img src="../../../assets/images/admin/solicitudes.png" alt="Lista de solicitudes de alta" width="700" height="auto">
</div>

!!! Tip "Más información"

    Para confirmar que un participante se ha registrado en el ecosistema, comprueba que su identificador descentralizado aparece en el Trust Anchor (el Trusted Issuers Registry).

    Puedes abrirlo en el navegador: [Trust Anchor](https://tir.citcom-vrain-dataspace.eu/v4/issuers/).

    O listar los DID registrados desde un terminal Linux:

    ```bash
    curl -s "https://tir.citcom-vrain-dataspace.eu/v4/issuers?page%5Bsize%5D=100" | jq '[.items[].did]'
    ```

    Una vez aceptado el participante, el operador todavía tiene que configurar a qué puede acceder; consulta [Control de acceso](access_control.md).
