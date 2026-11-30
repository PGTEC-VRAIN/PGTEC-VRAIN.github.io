[:material-arrow-left: Volver a Fuentes de datos](../index.md){ .pg-back-button }

## Confederación Hidrográfica del Júcar (CHJ) – SAIH

La **Confederación Hidrográfica del Júcar (CHJ)** es el organismo público responsable de la gestión del agua en la Demarcación Hidrográfica del Júcar, que abarca gran parte de la Comunitat Valenciana y zonas de Castilla-La Mancha, Aragón y Cataluña.

![Imagen del SAIH](../images/siah_img.png){ width="560" }

Su Sistema Automático de Información Hidrológica (**SAIH**) recoge datos hidrológicos y meteorológicos en tiempo real de toda la cuenca. PGTEC los lee de la API pública del SAIH Júcar.

## Datos utilizados

| Tipo de estación | Variables | Atributos |
|---|---|---|
| Aforos | Caudal (m³/s) | `waterFlow` |
| Embalses | Cota, volumen almacenado, caudales de entrada y salida, cota de vertido y capacidad | `valorCotaEmbalse`, `valorVolumenEmbalse`, `valorCaudalRecibido`, `valorCaudalSalida`, `cotaVertido`, `volumen__max_embalse` |
| Pluviómetros | Precipitación acumulada en 1 hora (l/m²) | `precipitation` |

Cada entidad incluye además el código de la estación, su nombre y la ubicación.

## Acceso en el espacio de datos

Tareas programadas recogen los datos cada **10 minutos** y los publican como entidades NGSI-LD a través del conector del proveedor:

- Estado actual (Orion-LD): `https://apisix-chj.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities`
- Series históricas (TimescaleDB, a través de Mintaka): `https://apisix-chj.pgtec-vrain-dataspace.eu/temporal/entities`

Para consultarlos hay que conocer la API NGSI-LD: consulta los [ejemplos de consulta](../../DataSpace/participants_and_services.md#querying-the-data).

Consulta [Datos en tiempo real](../../pipeline/real_time_data_flow/index.md) para ver el flujo y [Transacción de datos](../../DataSpace/verifiable_credentials.md) para un ejemplo de acceso.
