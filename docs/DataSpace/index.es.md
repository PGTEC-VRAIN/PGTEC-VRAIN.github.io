---
icon: material/hub
title: Espacio de datos
---
## Espacio de datos de PGTEC

El espacio de datos de PGTEC es un espacio de datos climáticos e hidrometeorológicos diseñado para compartir información entre organizaciones de forma gobernada e interoperable. No es un mero repositorio de ficheros, sino una infraestructura donde datos, modelos y servicios se intercambian con reglas claras de acceso y calidad.

Esta sección explica el papel del espacio de datos en el proyecto y sirve de puerta de entrada al resto de la documentación técnica.

### ¿Qué es el espacio de datos de PGTEC?

El espacio de datos de PGTEC conecta organizaciones que:

- Producen datos climáticos, hidrológicos y meteorológicos
- Explotan esos datos para servicios de predicción, análisis de riesgos y alerta temprana
- Necesitan garantías de gobernanza, trazabilidad y uso responsable de la información

Algunos de sus principios clave son:

- <strong>Interoperabilidad semántica</strong>   
  Los datos se representan con modelos de información comunes, basados en Smart Data Models, para que sistemas distintos se entiendan.

- <strong>Interoperabilidad técnica</strong>   
  El intercambio de datos se hace mediante API y componentes estandarizados, con tecnologías FIWARE y NGSI.

- <strong>Gobernanza y confianza</strong>   
  Los participantes se identifican con identificadores criptográficos y, progresivamente, con credenciales verificables que describen sus roles y permisos.

- <strong>Orientación a servicios</strong>   
  Además de datos en bruto, el espacio de datos expone flujos de procesado, modelos y servicios integrables en aplicaciones externas.

### Bloques principales

El espacio de datos de PGTEC se construye con varios bloques funcionales, cada uno descrito en su sección:

- <strong>Fuentes de datos y servicios</strong>   
  Proveedores de datos climáticos e hidrológicos, sus variables, frecuencia, cobertura y condiciones de uso.  
  Consulta [Fuentes de datos](../data_sources/index.md) y [Datos y servicios](../getting_started/data_and_services.md).

- <strong>Modelos de información comunes</strong>   
  Modelos de datos compartidos para series de predicción, observaciones y caudales, basados en Smart Data Models.  
  Consulta [Smart Data Models](../SmartDataModels/index.md).

- <strong>Flujo y procesado de datos</strong>   
  Ingesta, normalización, almacenamiento histórico y publicación, implementados con tareas programadas y componentes FIWARE.  
  Consulta [Flujo de datos](../pipeline/index.md).

- <strong>Identidad, confianza y acceso</strong>   
  La capa de identidad, donde se gestionan los participantes, sus identificadores y las credenciales que controlan el acceso. El acceso se decide con credenciales, listas de confianza y políticas ODRL.  
  Consulta [Identidades y credenciales verificables](identities_and_credentials.md), [Control de acceso](access_control.md) y la [Cartera custodiada](custodial_wallet.md).

- <strong>Marketplace y alta</strong>   
  El catálogo central donde los proveedores publican ofertas y los consumidores adquieren acceso, y el portal donde las organizaciones solicitan el alta.  
  Consulta [Marketplace](marketplace.md) y [Alta en el espacio de datos](../getting_started/onboarding.md).

- <strong>Participantes y servicios</strong>   
  Quién está hoy en el espacio de datos y qué servicios publica cada participante.  
  Consulta [Participantes y servicios](participants_and_services.md).

- <strong>Infraestructura y operación</strong>   
  Cómo se despliega el espacio de datos (Terraform sobre k3s), cómo funcionan la red y los certificados, el panel de administración y la resolución de problemas.  
  Consulta [Despliegue](deployment.md), [Red y certificados](network_and_certificates.md), [FDSC Dashboard](dashboard.md) y [Operación](operations.md).

### ¿Cómo usar esta sección?

Las páginas se agrupan por público:

- **Quiero entender el espacio de datos**: lee esta introducción, la [arquitectura](arquitecture.md) y [Participantes y servicios](participants_and_services.md).
- **Quiero usar un servicio**: consulta [Obtener credenciales](keycloak.md) y después [Transacción de datos](verifiable_credentials.md) para un recorrido por línea de comandos, o entra en un cuadro de mando con una cartera o un certificado digital ([Cartera custodiada](custodial_wallet.md)).
- **Quiero publicar un servicio o datos**: ve a [Publicar ofertas](marketplace.md) y [Control de acceso](access_control.md).
- **Quiero unirme como participante**: sigue [Unirse al espacio de datos](../getting_started/join_data_space.md) y [Alta en el espacio de datos](../getting_started/onboarding.md).
- **Soy ciudadano**: consulta [cómo unirse como ciudadano](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania); no hace falta conector.
- **Administro el espacio de datos**: consulta [Alta de participantes](admin_portal_onboarding.md), [Despliegue](deployment.md), [FDSC Dashboard](dashboard.md) y [Operación](operations.md).
