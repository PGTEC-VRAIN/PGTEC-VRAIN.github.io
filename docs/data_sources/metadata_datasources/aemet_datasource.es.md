[:material-arrow-left: Volver a Fuentes de datos](../index.md){ .pg-back-button }

## Agencia Estatal de Meteorología (AEMET)

La **Agencia Estatal de Meteorología (AEMET)** es el organismo oficial del Gobierno de España responsable de observar, predecir y estudiar los fenómenos meteorológicos. PGTEC usa su servicio [AEMET OpenData](https://opendata.aemet.es/centrodedescargas/inicio).

## Datos utilizados

Observaciones de las estaciones meteorológicas de AEMET en la **Comunitat Valenciana**:

| Variable | Atributo |
|---|---|
| Temperatura del aire | `temperature` |
| Humedad relativa | `relativeHumidity` |
| Precipitación | `precipitation` |
| Presión atmosférica | `pressure` |
| Velocidad del viento | `windSpeed` |
| Dirección del viento | `windDirection` |

AEMET es también la fuente de la predicción **HARMONIE-AROME**, que la SmartFlow API toma directamente de AEMET, y de los datos de radar que usa Nowcast.

!!! note "Calidad de los datos"

    Los datos en tiempo real solo pasan controles automáticos, por lo que pueden contener errores ocasionales.

## Acceso en el espacio de datos

Tareas programadas recogen los datos cada **10 minutos** y los publican como entidades NGSI-LD a través del conector del proveedor:

- Estado actual (Orion-LD): `https://apisix-aemet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities`
- Series históricas (TimescaleDB, a través de Mintaka): `https://apisix-aemet.pgtec-vrain-dataspace.eu/temporal/entities`

Para consultarlos hay que conocer la API NGSI-LD: consulta los [ejemplos de consulta](../../DataSpace/participants_and_services.md#querying-the-data).

Consulta [Datos en tiempo real](../../pipeline/real_time_data_flow/index.md) para ver el flujo y [Transacción de datos](../../DataSpace/verifiable_credentials.md) para un ejemplo de acceso.
