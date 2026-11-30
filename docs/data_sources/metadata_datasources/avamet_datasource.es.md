[:material-arrow-left: Volver a Fuentes de datos](../index.md){ .pg-back-button }

## Associació Valenciana de Meteorologia (AVAMET)

[AVAMET](https://www.avamet.org/mxo-meteoxarxaonline.html) es una asociación meteorológica valenciana que gestiona la red de estaciones más densa de la región, lo que ofrece una imagen local detallada de la lluvia y otras variables.

## Datos utilizados

| Variable | Atributo |
|---|---|
| Temperatura del aire (actual, máxima y mínima) | `temperature`, `temp_max`, `temp_min` |
| Humedad relativa | `humidity` |
| Precipitación | `precipitation` |
| Velocidad del viento (media y máxima) | `wind_speed`, `wind_max_speed` |
| Dirección del viento | `wind_direction` |

Cada entidad incluye además el código de la estación, su nombre, el municipio y la ubicación.

## Acceso en el espacio de datos

Tareas programadas recogen los datos cada **10 minutos** y los publican como entidades NGSI-LD a través del conector del proveedor:

- Estado actual (Orion-LD): `https://apisix-avamet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities`
- Series históricas (TimescaleDB, a través de Mintaka): `https://apisix-avamet.pgtec-vrain-dataspace.eu/temporal/entities`

Para consultarlos hay que conocer la API NGSI-LD: consulta los [ejemplos de consulta](../../DataSpace/participants_and_services.md#querying-the-data).

Consulta [Datos en tiempo real](../../pipeline/real_time_data_flow/index.md) para ver el flujo y [Transacción de datos](../../DataSpace/verifiable_credentials.md) para un ejemplo de acceso.
