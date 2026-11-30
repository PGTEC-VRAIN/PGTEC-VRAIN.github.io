[:material-arrow-left: Back to Data Sources](../index.md){ .pg-back-button }

## Agencia Estatal de Meteorología (AEMET)

The **State Meteorological Agency (AEMET)** is the official Spanish government body responsible for observing, forecasting and studying meteorological phenomena. PGTEC uses its [AEMET OpenData](https://opendata.aemet.es/centrodedescargas/inicio) service.

## Data used

Observations of the AEMET weather stations in the **Comunitat Valenciana**:

| Variable | Attribute |
|---|---|
| Air temperature | `temperature` |
| Relative humidity | `relativeHumidity` |
| Precipitation | `precipitation` |
| Atmospheric pressure | `pressure` |
| Wind speed | `windSpeed` |
| Wind direction | `windDirection` |

AEMET is also the source of the **HARMONIE-AROME** forecast, which the SmartFlow API takes directly from AEMET, and of the radar data used by Nowcast.

!!! note "Data quality"

    Real-time data are subject to automatic checks only, so they may contain occasional errors.

## Access in the data space

Scheduled jobs collect the data every **10 minutes** and publish them as NGSI-LD entities through the connector of the provider:

- Current state (Orion-LD): `https://apisix-aemet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities`
- Historical series (TimescaleDB, through Mintaka): `https://apisix-aemet.pgtec-vrain-dataspace.eu/temporal/entities`

To query them you need to know the NGSI-LD API: see the [query examples](../../DataSpace/participants_and_services.md#querying-the-data).

See [Real Time Data](../../pipeline/real_time_data_flow/index.md) for the flow and [Data transaction](../../DataSpace/verifiable_credentials.md) for an example of access.
