---
hide:
  - toc
title: FDSC Dashboard
---

## Introducción

Cada conector del espacio de datos incluye un **panel de administración** donde el proveedor puede revisar lo que tiene configurado en su conector: políticas de acceso, emisores de confianza y quién usa sus servicios. Es el fork de PGTEC del [FDSC Dashboard](https://github.com/SEAMWARE/fdsc-dashboard) (Vue 3 y Vuetify), publicado como una única imagen de contenedor que sirve para **cualquier participante** y se configura solo con variables de entorno.

El panel de un participante está en `dashboard-<participante>.pgtec-vrain-dataspace.eu` (por ejemplo `dashboard-iiama…`) y se accede con la cuenta de Keycloak del participante.

## Qué muestra

### Políticas en lenguaje natural

Las políticas ODRL se muestran como frases legibles («Los participantes con el rol *tetis_user* pueden *usar* el recurso `/tetis/*`»), con el JSON original bajo demanda en un bloque de código copiable. Las políticas con restricciones, permisos y prohibiciones se explican cláusula a cláusula.

### Por servicio

El almacén de políticas ODRL no conoce los «servicios»: solo guarda políticas. El panel deduce el servicio, la variante, el beneficiario y el pedido a partir del identificador de la política, que sigue este patrón:

```
https://<owner>/policy/[<organisation>/]<service>-access[-<variant>][-urn:ngsi-ld:product-order:<id>]
```

La pestaña **Por servicio** agrupa las políticas por servicio (por ejemplo `tetis`, `water4cast`, `hidris`) y muestra para cada uno las creadas a mano y las creadas por compras, con el comprador y el pedido.

Un filtro limita la vista a las políticas del propio proveedor, para que cada participante vea solo lo que afecta a sus servicios.

### Emisores de confianza

Las listas de emisores de confianza (TIL y TIR) y la configuración de credenciales (CCS) del conector, con sus tipos de credencial y roles permitidos. Consulta [Control de acceso](access_control.md).

### Registro de uso

La vista **Registro de uso** muestra quién usa los servicios, en dos pestañas:

- **Pedidos**: pedidos de las ofertas del participante, leídos de la API de TM Forum del marketplace (comprador, oferta, estado y fecha).
- **Accesos**: peticiones que llegan a la pasarela APISIX del participante, leídas de sus registros de acceso. Opciones:
    - *Resumen por usuario*: una tabla con cada persona o máquina que ha accedido, primer y último acceso, número de peticiones y servicios usados.
    - *Peticiones (por usuario y minuto)*: peticiones individuales agrupadas por usuario y minuto.
    - Intervalo de 1 hora, 6 horas, 24 horas o 7 días.

La pestaña **Pedidos**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/dashboard_usage_orders.png" alt="Vista Registro de uso del FDSC Dashboard con los pedidos" width="100%" height="auto">
</div>

En cada acceso, la identidad de quien llama procede del **token de acceso** que recibió APISIX: nombre de usuario, roles, organización (`did:web`) y tipo de credencial. Para ello, el formato de registro de la pasarela se amplía con el contenido (nunca la firma) del JWT. En el registro solo se guarda el contenido, y el token en sí no se almacena nunca.

!!! info "Privacidad"

    El registro de uso muestra identificadores personales de los usuarios de los participantes. El panel exige iniciar sesión con el Keycloak del participante y solo lee los registros de su propio namespace. Limita las cuentas con acceso a los administradores del participante.

## Cómo funciona

```
 Browser ── OIDC (Keycloak) ──►  Dashboard (static Vue app)
                                    │
                                    ▼
                           Express server (BFF)
          ┌──────────────┬───────────┴───────────┬─────────────────┐
          ▼              ▼                       ▼                 ▼
   /api/til  /api/tir   /api/ccs            /api/odrl         /api/usage
   (trusted lists)  (credentials config)    (policies)    orders: TM Forum
                                                          accesses: APISIX logs
                                                          (Kubernetes API)
```

El servidor hace de intermediario con las API del conector, así que el navegador nunca habla directamente con ellas. Los endpoints de uso leen los registros de APISIX con la API de Kubernetes, mediante una cuenta de servicio dedicada cuyo rol se limita a leer pods y sus registros en el namespace del participante.

## Configuración

Se usa la misma imagen para todos los participantes. El módulo de Terraform (`test_dsc_v10`) fija estos valores por participante; los principales son:

| Variable | Finalidad |
|---|---|
| `PROVIDER_DID` | DID del participante, usado en el filtro de «políticas propias» y en los pedidos |
| `TMF_API_URL` | API de TM Forum del marketplace, usada para los pedidos |
| `ACCESS_LOGS_NAMESPACE` | Namespace del APISIX cuyos registros de acceso se leen |
| `ACCESS_LOGS_SELECTOR`, `ACCESS_LOGS_CONTAINER` | Selector de pods y contenedor de APISIX (por defecto `app.kubernetes.io/name=apisix` y `apisix`) |

En Terraform se activa por participante con `dashboard_usage_enabled = true` y las variables de la imagen (`dashboard_image_repository`, `dashboard_image_tag`). La imagen se publica en GitHub Container Registry al subir una etiqueta `v*` al repositorio y, como el registro es privado, cada namespace recibe un secreto de descarga copiado de un namespace de origen.

La interfaz en español es la predeterminada y también hay inglés. El aspecto sigue el del marketplace de PGTEC (logotipos y colores).

## Componente sustituido

`apisix-dashboard` (la interfaz de administración de la pasarela) ya no forma parte del despliegue del conector (consumía recursos y no se usaba); este panel cubre las necesidades de administración del conector.

## Páginas relacionadas

- [Control de acceso](access_control.md), [Marketplace](marketplace.md) y [Despliegue](deployment.md).
