---
title: Participants and Services
---

## Introduction

This page lists the organisations that take part in the PGTEC data space today and the services each one publishes. Every service listed here is protected by its provider's connector: to use it you need a verifiable credential with the role the offer grants (see [Access control](access_control.md)), and offers are discovered and acquired in the [Marketplace](https://marketplace.pgtec-vrain-dataspace.eu).

Hostnames follow the convention `<component>-<participant>.pgtec-vrain-dataspace.eu` described in [Network and certificates](network_and_certificates.md).

## Participants

<div class="nowrap-first" markdown>

| Participant | Organisation | Main role | Namespace |
|---|---|---|---|
| `iiama` | Instituto de Ingeniería del Agua y Medio Ambiente, UPV | Service provider (hydrological models and dashboards) | `iiama` |
| `vrain` | Instituto Valenciano de Investigación en Inteligencia Artificial, UPV | Service provider (flood simulation, nowcast, SmartFlow API) | `vrain-pgtec` |
| `aemet` | Agencia Estatal de Meteorología | Data provider (observations) | `aemet` |
| `avamet` | Associació Valenciana de Meteorologia | Data provider (observations) | `avamet` |
| `chj` | Confederación Hidrográfica del Júcar | Data provider (SAIH: gauges, reservoirs, rain gauges) | `chj` |
| `ciudadania` | Citizen credential issuer (`keycloak-ciudadania`) | Issues a `ServiceCredential` to people without a connector | `ciudadania` |
| *Marketplace* | Central marketplace (`marketplace-v10`) | Shared service | `marketplace-v10` |
| *Trust Anchor* | TIR / TIL | Shared service | `trust-anchor` |
| *Onboarding* | Membership portal | Shared service | `onboarding` |

</div>

!!! note "Namespace of VRAIN"

    VRAIN's namespace is `vrain-pgtec` because `vrain` is already used by another data space in the same cluster.

## Data providers

AEMET, AVAMET and CHJ each run a connector plus a **real-time layer** (Airflow, Orion-LD, Mintaka, TimescaleDB). Airflow DAGs ingest the source every **10 minutes** and publish the data as NGSI-LD entities ([Data Flow](../pipeline/index.md), [Smart Data Models](../SmartDataModels/index.md)). Each offer exposes two endpoints behind the provider's APISIX gateway.

| Provider | Offer | Source |
|---|---|---|
| AEMET | Weather observations of AEMET stations in the Comunitat Valenciana, real time and history | AEMET OpenData |
| AVAMET | Observations of the AVAMET station network, the densest in the region | AVAMET |
| CHJ | SAIH Júcar: gauging stations, reservoirs and rain gauges, real time and history | SAIH of the Confederación Hidrográfica del Júcar |

For these providers a single policy covers both endpoints and filters by **entity type** (for instance `WeatherStation`) rather than by path.

### Endpoints

**Current data**, from the Orion-LD context broker:

```text
https://apisix-aemet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities
https://apisix-avamet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities
https://apisix-chj.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities
```

**Historical data**, stored in TimescaleDB and queried through Mintaka:

```text
https://apisix-aemet.pgtec-vrain-dataspace.eu/temporal/entities
https://apisix-avamet.pgtec-vrain-dataspace.eu/temporal/entities
https://apisix-chj.pgtec-vrain-dataspace.eu/temporal/entities
```

### Querying the data { #querying-the-data }

!!! tip "You need to know NGSI-LD"

    These endpoints follow the **NGSI-LD** standard. To build your requests you need to know its API and data model (entities, properties, `@context`, query and temporal query parameters): see the [ETSI NGSI-LD API specification](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/009/01.06.01_60/gs_CIM009v010601p.pdf).

    Every request also needs an access token in the `Authorization` header. [Data transaction](verifiable_credentials.md) explains how to obtain it.

Current precipitation and position of the AEMET stations:

```bash
curl -G 'https://apisix-aemet.pgtec-vrain-dataspace.eu/ngsi-ld/v1/entities' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Accept: application/ld+json' \
  -H 'Link: <https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context-v1.8.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"' \
  --data-urlencode 'type=WeatherStation' \
  --data-urlencode 'idPattern=^urn:ngsi-ld:WeatherObserved:AEMET:.*' \
  --data-urlencode 'attrs=precipitation,latitude,longitude' | jq
```

Observations of the AEMET stations between two instants:

```bash
curl -G 'https://apisix-aemet.pgtec-vrain-dataspace.eu/temporal/entities' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Accept: application/ld+json' \
  -H 'Link: <https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"' \
  --data-urlencode 'type=WeatherStation' \
  --data-urlencode 'idPattern=^urn:ngsi-ld:WeatherObserved:AEMET:.*' \
  --data-urlencode 'timerel=between' \
  --data-urlencode 'timeAt=2026-10-23T00:00:00Z' \
  --data-urlencode 'endTimeAt=2026-10-23T00:10:00Z' | jq
```

For another provider, change the gateway host and the entity identifiers (for example `urn:ngsi-ld:WeatherObserved:AVAMET:.*`).

## Service providers

### IIAMA

| Service | What it does | URL |
|---|---|---|
| **TETIS Dashboard** | Flood forecasting and scenario simulation in the gullies of l'Horta Sud with the distributed hydrological model TETIS. Runs on a 100 m grid and computes flow at 1,638 points. Forecast rainfall from 8 weather models, colour alerts (SNCZI return periods and SAIH thresholds), historical storms and user storms, and real-time data of the data space on the same map. | [tetis-dashboard-iiama.pgtec-vrain-dataspace.eu](https://tetis-dashboard-iiama.pgtec-vrain-dataspace.eu/) |
| **Water4Cast Dashboard** | Climate and water predictions for irrigation management in the Júcar river system: short-term (15 days), sub-seasonal (8 weeks) and seasonal (6–7 months) horizons; drought indices, inflows to reservoirs, and net/gross irrigation needs for 37 agricultural demand units. | [water4cast-dashboard-iiama.pgtec-vrain-dataspace.eu](https://water4cast-dashboard-iiama.pgtec-vrain-dataspace.eu/) |

Roles of TETIS: `tetis_user` grants the weather-model forecasts (map, hydrographs and alerts); `tetis_admin` additionally grants historical storms, scenario simulations and the run history.

### VRAIN

| Service | What it does | URL |
|---|---|---|
| **Hidris** | 2D flood simulation (shallow-water equations with ANUGA) executed on a high-performance computing cluster. Choice of terrain (5 m digital terrain model of the Comunitat Valenciana, 50 cm LiDAR), storms and inflow hydrographs (importable from TETIS with "Send to Hidris"), 2D/3D results and impact indicators (flooded area, affected buildings and critical infrastructure). Role `hidris_user`. | [hidris-vrain.pgtec-vrain-dataspace.eu](https://hidris-vrain.pgtec-vrain-dataspace.eu/) |
| **Nowcast** | Very short-term rainfall prediction for early flood warning, combining AEMET radar and rain gauges, AVAMET gauges and numerical models; continuous verification against observations; interactive map, REST and NGSI-LD APIs. | [nowcast-vrain.pgtec-vrain-dataspace.eu](https://nowcast-vrain.pgtec-vrain-dataspace.eu/) |
| **SmartFlow API** | Weather forecasts of several models in a single format. Machine-to-machine access with a `MachineCredential` or from web applications with a `ServiceCredential`, both with role `smartflow_user`. Swagger documentation at [smartflow-vrain.pgtec-vrain-dataspace.eu/docs](https://smartflow-vrain.pgtec-vrain-dataspace.eu/docs). | Web: [smartflow-vrain.pgtec-vrain-dataspace.eu/auth](https://smartflow-vrain.pgtec-vrain-dataspace.eu/auth)<br>API: `https://apisix-vrain.pgtec-vrain-dataspace.eu/smartflow/` |
| **DEM service** | Terrain-model catalogue, clips and editing, with IGN 50 cm terrain import. Used by Hidris and exposed to other applications with role `dem_user`. Currently deployed in the development environment only. | via VRAIN's gateway |

### Citizens

People who do not belong to an organisation with a connector, including those of consumer organisations that choose not to deploy one, get their credential from the `ciudadania` participant, whose Keycloak (`keycloak-ciudadania`) acts as the verifiable-credential issuer for them. Its credentials carry the role `citizen` (and, while the TETIS policy requires it, `tetis_user`). Each provider decides in its own trusted list and policies what a citizen credential can do: for example, in Hidris a citizen only sees the **published** simulations, and TETIS, Water4Cast and Nowcast have dedicated citizen policies.

To join, follow [how to join as a citizen](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania): you only need your name and an e-mail address.

## How services are connected

Services combine with each other through the data space itself:

- TETIS Dashboard shows real-time observations from AEMET, AVAMET and CHJ and uses Open-Meteo forecasts.
- TETIS can send a hydrograph to Hidris, which runs the detailed 2D simulation.
- Nowcast uses AEMET radar and stations, AVAMET stations and numerical weather prediction models.
- The SmartFlow API is the common source of forecast data. It relies on an Open-Meteo server run inside the data space (AROME, ICON-EU, IFS, GFS, GEM and UK Met Office models) and on AEMET HARMONIE-AROME.

```
 AEMET   AVAMET   CHJ            NWP models (Open-Meteo, HARMONIE-AROME)
   │       │       │                 │
   └───────┴───┬───┴─────────────────┤
               ▼                     ▼
        NGSI-LD (Orion/Mintaka)   SmartFlow API
               │                     │
     ┌─────────┼─────────┬───────────┘
     ▼         ▼         ▼
  TETIS     Nowcast   Water4Cast
     │
     └──► Hidris (2D simulation, HPC)
```

## Dashboards and portals

| Portal | URL |
|---|---|
| Marketplace | `marketplace.pgtec-vrain-dataspace.eu` |
| Onboarding portal | `onboarding.pgtec-vrain-dataspace.eu` |
| Admin dashboard of each connector | `dashboard-<participant>.pgtec-vrain-dataspace.eu` ([FDSC Dashboard](dashboard.md)) |
| Trust Anchor (read) | `tir.citcom-vrain-dataspace.eu` |

The user-facing dashboards (TETIS, Water4Cast, Hidris, Nowcast, SmartFlow documentation) sit behind an **OID4VC login portal**: the user logs in by scanning a QR code with a compatible wallet or with a digital certificate.
