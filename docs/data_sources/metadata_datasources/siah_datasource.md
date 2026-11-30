[:material-arrow-left: Back to Data Sources](../index.md){ .pg-back-button }

## Confederación Hidrográfica del Júcar (CHJ) – SAIH

The **Júcar Hydrographic Confederation (CHJ)** is the public body responsible for water management in the Júcar River Basin District, which covers a large part of the Valencian Community and areas of Castilla-La Mancha, Aragón and Cataluña.

![SAIH image](../images/siah_img.png){ width="560" }

Its Automatic Hydrological Information System (**SAIH**) collects real-time hydrological and meteorological data from the whole basin. PGTEC reads them from the public API of the SAIH Júcar.

## Data used

| Station type | Variables | Attributes |
|---|---|---|
| Gauging stations | Water flow (m³/s) | `waterFlow` |
| Reservoirs | Water elevation, stored volume, inflow and outflow, spillway elevation and capacity | `valorCotaEmbalse`, `valorVolumenEmbalse`, `valorCaudalRecibido`, `valorCaudalSalida`, `cotaVertido`, `volumen__max_embalse` |
| Rain gauges | Precipitation accumulated in 1 hour (l/m²) | `precipitation` |

Each entity also carries the station code, its name and the location.

## Access in the data space

Scheduled jobs collect the data every **10 minutes** and publish them as NGSI-LD entities through the connector of the provider:

- Current state (Orion-LD): `https://apisix-chj.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities`
- Historical series (TimescaleDB, through Mintaka): `https://apisix-chj.pgtec-vrain-dataspace.eu/temporal/entities`

To query them you need to know the NGSI-LD API: see the [query examples](../../DataSpace/participants_and_services.md#querying-the-data).

See [Real Time Data](../../pipeline/real_time_data_flow/index.md) for the flow and [Data transaction](../../DataSpace/verifiable_credentials.md) for an example of access.
