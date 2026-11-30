---
title: Arquitectura
---

## Arquitectura del espacio de datos de PGTEC

Esta página describe la arquitectura técnica del espacio de datos de PGTEC tal como está **desplegada actualmente**:

- Cómo se conectan los participantes al espacio de datos.
- Qué servicios comunes comparten todos.
- Qué componentes forman el FIWARE Data Space Connector (FDSC) de cada participante.
- Dónde y cómo se ejecuta todo.

Complementa la introducción general de la página [Espacio de datos](index.md). Las páginas enlazadas al final profundizan en cada tema.

La arquitectura está diseñada para:

- Permitir que varias organizaciones compartan datos y servicios climáticos e hidrológicos.
- Que cada participante mantenga el control de los datos y servicios que expone.
- Aplicar reglas comunes de confianza, control de acceso e interoperabilidad.

En el centro están los **FIWARE Data Space Connectors** (uno por participante) y un pequeño conjunto de **servicios compartidos de confianza y descubrimiento** (Trust Anchor, Marketplace y portal de Onboarding), todo desplegado en Kubernetes.

## Participantes y roles

Desde el punto de vista del espacio de datos, los participantes desempeñan uno o varios roles:

- **Proveedores de datos**
  Organizaciones que exponen datos observados o de predicción con su propio conector.
  Ejemplos: AEMET, CHJ, AVAMET y otros proveedores de datos climáticos.

- **Proveedores de servicios**
  Organizaciones que exponen servicios de valor añadido (modelos hidrológicos, cuadros de mando, simulaciones, API) que consumen datos del espacio y publican sus resultados como servicios.
  Ejemplos: IIAMA (TETIS, Water4Cast) y VRAIN (Hidris, nowcast, SmartFlow API).

- **Consumidores de datos**
  Cualquier participante, o ciudadano con una credencial válida, que consume datos o servicios publicados por los proveedores.

- **Operador del espacio de datos**
  Gestiona los servicios compartidos (Trust Anchor, Marketplace, Onboarding) y decide quién es admitido.

La mayoría de participantes tienen más de un rol. Por ejemplo, IIAMA y VRAIN consumen datos climáticos y ofrecen servicios construidos sobre ellos.

## Arquitectura general

El espacio de datos se compone de:

1. **Un FIWARE Data Space Connector por participante**, cada uno en su namespace de Kubernetes.
2. **Servicios compartidos**: Trust Anchor, Marketplace central, portal de Onboarding, emisor ciudadano y una cartera custodiada para acceder con certificado digital.
3. **Identidad por participante**: el Keycloak de cada participante actúa como **emisor** de credenciales verificables (OID4VC) para sus usuarios y publica una identidad `did:web`.
4. **Un clúster Kubernetes (k3s) en un servidor de la UPV** que lo aloja todo, expuesto a internet con nombres DNS públicos sobre HTTPS.

![Arquitectura general](./images/architecture.svg){ width="1200" }

Cada participante se conecta mediante *su propio* conector. El conector es una pasarela estandarizada donde:

- Las peticiones entrantes se autentican con credenciales verificables.
- Las políticas de uso (ODRL) se aplican antes de devolver cualquier dato.
- Los datos se exponen mediante API interoperables (NGSI-LD, TM Forum).

### Convención de nombres

Todos los servicios siguen el patrón `<componente>-<participante>.<dominio>` y las identidades son `did:web:<participante>.<dominio>`:

| Componente | Ejemplo |
|---|---|
| Keycloak (emisor) | `keycloak-avamet.pgtec-vrain-dataspace.eu` |
| Verificador | `verifier-avamet.pgtec-vrain-dataspace.eu` |
| Pasarela APISIX | `apisix-avamet.pgtec-vrain-dataspace.eu` |
| Documento DID | `avamet.pgtec-vrain-dataspace.eu/.well-known/did.json` |
| Panel de administración | `dashboard-iiama.pgtec-vrain-dataspace.eu` |
| Trust Anchor | `tir.citcom-vrain-dataspace.eu` |

Los detalles de DNS y certificados están en [Red y certificados](network_and_certificates.md).

## Servicios compartidos de confianza y gobernanza

### Trust Anchor

El **Trust Anchor** es la raíz de confianza del espacio de datos. Garantiza que solo interactúen participantes autenticados y autorizados.

- **Trusted Issuers Registry (TIR)**: la lista de participantes (DID) admitidos en el espacio de datos. Todos los verificadores la consultan para decidir si aceptan una credencial emitida por alguien.

Su API de lectura es pública, así que cualquier verificador (o cualquier persona) puede comprobar si una organización es miembro.

!!! note "Dos tipos de lista de emisores de confianza"

    El TIR *central* responde a «¿es esta organización miembro del espacio de datos?». Cada proveedor tiene además una TIL *local* que responde a «¿puede esta credencial acceder a **mis** servicios?». Consulta [Control de acceso](access_control.md).

### Marketplace

El **Marketplace** es el catálogo central donde los proveedores publican datos y servicios como ofertas gobernadas y donde los consumidores las descubren y adquieren acceso. Se basa en el [Business API Ecosystem](https://github.com/FIWARE-TMForum/business-ecosystem-logic-proxy) con las API de TM Forum, con extensiones de PGTEC:

- Acceso con credencial verificable (cartera) **o** con certificado digital mediante la [cartera custodiada](custodial_wallet.md).
- Políticas mostradas en lenguaje natural, con el JSON original disponible bajo demanda.
- Una sección `/guides` en la aplicación para proveedores y consumidores.
- Notificaciones por correo al crear pedidos y cambiar su estado.
- Interfaz completamente traducida al español.

Cuando un consumidor adquiere una oferta, la gestión de contratos del Marketplace avisa al conector del proveedor, que escribe las políticas de acceso y las entradas de confianza correspondientes. Consulta [Control de acceso](access_control.md) y [Marketplace](marketplace.md).

### Emisión de credenciales (Keycloak con OID4VC)

**No hay un único emisor central**. Cada participante ejecuta su propio Keycloak con el plugin OID4VC y emite credenciales (`LegalPersonCredential`, `ServiceCredential`, `MachineCredential`) a sus usuarios. La confianza en que ese participante puede emitirlas procede de estar registrado en el Trust Anchor.

Las personas sin conector usan el **emisor ciudadano** (`keycloak-ciudadania`), el Keycloak del participante `ciudadania`, que les emite una `ServiceCredential` para que no tengan que desplegar nada ([cómo unirse como ciudadano](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania)). Consulta [Obtener credenciales](keycloak.md) e [Identidades y credenciales](identities_and_credentials.md).

### Portal de Onboarding

Las organizaciones solicitan el alta con un formulario web (identidad, DID y acuerdo de adhesión firmado). Los administradores revisan la solicitud y, si la aprueban, registran el DID del participante en el Trust Anchor. El mismo portal crea las cuentas ciudadanas, que solo requieren nombre y correo. Consulta [Alta en el espacio de datos](../getting_started/onboarding.md) y [Alta de participantes](admin_portal_onboarding.md).

## FIWARE Data Space Connector

Cada participante ejecuta su propio conector (chart de Helm `data-space-connector`, versión 10.x, desplegado con Terraform desde el módulo `test_dsc_v10`). Sus componentes, agrupados por función:

![Arquitectura detallada del conector](./images/detailed_architecture_connector.svg){ width="1200" }

### Autenticación y autorización

- **Pasarela APISIX** — punto de entrada público. Cada petición a una ruta protegida se comprueba antes de reenviarla.
- **OPA + ODRL-PAP** — punto de decisión de políticas. Evalúa las políticas ODRL del punto de administración contra los atributos de la credencial.
- **VCVerifier** — comprueba las presentaciones verificables de los clientes y, si son válidas, emite un token de acceso (JWT) de corta duración.
- **Credentials Config Service (CCS)** — indica al verificador qué tipos de credencial se aceptan en cada servicio y qué listas de confianza consultar.
- **Trusted Issuers List (local)** — la lista propia del proveedor de quién accede a sus servicios y con qué roles.
- **Keycloak** — emisor de credenciales verificables para los usuarios del participante.

### Publicación y descubrimiento de datos

- **Context broker NGSI-LD**: todos los conectores incluyen Scorpio. Los proveedores con capa de tiempo real sirven sus datos con Orion-LD, con Mintaka y TimescaleDB para las consultas temporales.
- **API de TM Forum y Contract Management** — exponen el catálogo del proveedor y gestionan el ciclo de vida de las compras (crear, cambiar y revocar accesos).

### Servicios propios de cada proveedor

Detrás de la pasarela, cada proveedor publica sus servicios como rutas de APISIX: los cuadros de mando de TETIS y Water4Cast (IIAMA), el modelo Hidris y nowcast (VRAIN), la SmartFlow API, etc. Los proveedores con datos en tiempo real ejecutan además Airflow, Orion-LD, Mintaka y TimescaleDB ([Flujo de datos](../pipeline/index.md)).

### Panel de administración

Cada conector puede ejecutar el [FDSC Dashboard](dashboard.md), una interfaz de administración con las políticas ODRL del proveedor explicadas en lenguaje natural y agrupadas por servicio, las listas de confianza y un registro de uso.

## Flujo de una petición

La secuencia siguiente resume lo que ocurre cuando un consumidor llama a un servicio protegido:

```
Consumer            Provider Keycloak        Provider verifier         APISIX + OPA        Service
   │  (1) credential     │                          │                      │                │
   │◄────────────────────┤  VC issued (OID4VC)      │                      │                │
   │  (2) present VP ───────────────────────────────►│                      │                │
   │                     │       (3) signature + issuer in TIR/TIL?        │                │
   │◄───────────────────────────── access token (JWT) ┤                      │                │
   │  (4) request + JWT ────────────────────────────────────────────────────►│                │
   │                     │                          │       (5) ODRL policy ok? ──────────────►
   │◄────────────────────────────────────────────────────────────── response ┤◄───────────────┤
```

1. El usuario obtiene una credencial del Keycloak de su organización (o de la cartera custodiada, con certificado digital).
2. El cliente presenta la credencial al **verificador del proveedor**.
3. El verificador comprueba la firma, resuelve el DID del emisor y lo busca en el Trust Anchor y en la TIL local del proveedor.
4. Con el token obtenido, el cliente llama a APISIX.
5. APISIX pregunta a OPA si alguna política ODRL permite esa ruta, método y credencial. Solo entonces la petición llega al servicio.

## Espacio de datos mínimo viable (MVDS)

El proyecto empezó con un alcance reducido para validar las interacciones clave: Trust Anchor, unos pocos conectores de organismos climáticos y un conector del IIAMA como consumidor de datos climáticos y proveedor de servicios hidrológicos.

![Arquitectura del MVDS](./images/mvds.svg){ width="1200" }

El despliegue ha crecido más allá del MVDS: el Marketplace central, la emisión de credenciales por participante, el portal de Onboarding, el emisor ciudadano, los servicios de VRAIN y el acceso con certificado digital están en funcionamiento. El diagrama destaca el alcance inicial dentro del despliegue actual.

## Infraestructura

El espacio de datos funciona en un **clúster Kubernetes k3s** en un servidor de la UPV, expuesto a internet con nombres DNS públicos y certificados de Let's Encrypt. Cada conector se ejecuta en **su propio namespace**, junto con sus servicios auxiliares (bases de datos, Keycloak, cuadros de mando). Todo se declara como código Terraform.

Consulta [Despliegue e infraestructura](deployment.md) para ver las capas y [Operación](operations.md) para los problemas habituales.

!!! info "Historia"

    El espacio de datos se diseñó y desplegó inicialmente en AWS (Kubernetes gestionado). Después se trasladó a un servidor de la UPV con k3s. La arquitectura de componentes no cambió.

## Páginas relacionadas

- [Red y certificados](network_and_certificates.md): dominios públicos, HTTPS y cómo confía un servicio en otro.
- [Control de acceso](access_control.md): verificador, listas de confianza, políticas ODRL y flujo de compra.
- [Identidades y credenciales](identities_and_credentials.md) y [DID](did.md): la capa de identidad.
- [FDSC Dashboard](dashboard.md): interfaz de administración de cada conector.
- [Cartera custodiada](custodial_wallet.md): acceso con certificado digital.
- [Fuentes de datos](../data_sources/index.md), [Datos y servicios](../getting_started/data_and_services.md) y [Flujo de datos](../pipeline/index.md): los datos que circulan por los conectores.
