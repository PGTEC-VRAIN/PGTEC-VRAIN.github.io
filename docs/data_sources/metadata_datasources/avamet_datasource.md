[:material-arrow-left: Back to Data Sources](../index.md){ .pg-back-button }

## Associació Valenciana de Meteorologia (AVAMET)

[AVAMET](https://www.avamet.org/mxo-meteoxarxaonline.html) is a Valencian meteorological association that runs the densest network of weather stations in the region, which gives a detailed local picture of rainfall and other variables.

## Data used

| Variable | Attribute |
|---|---|
| Air temperature (current, maximum and minimum) | `temperature`, `temp_max`, `temp_min` |
| Relative humidity | `humidity` |
| Precipitation | `precipitation` |
| Wind speed (mean and maximum) | `wind_speed`, `wind_max_speed` |
| Wind direction | `wind_direction` |

Each entity also carries the station code, its name, the town and the location.

## Access in the data space

Scheduled jobs collect the data every **10 minutes** and publish them as NGSI-LD entities through the connector of the provider:

- Current state (Orion-LD): `https://apisix-avamet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities`
- Historical series (TimescaleDB, through Mintaka): `https://apisix-avamet.pgtec-vrain-dataspace.eu/temporal/entities`

To query them you need to know the NGSI-LD API: see the [query examples](../../DataSpace/participants_and_services.md#querying-the-data).

See [Real Time Data](../../pipeline/real_time_data_flow/index.md) for the flow and [Data transaction](../../DataSpace/verifiable_credentials.md) for an example of access.
