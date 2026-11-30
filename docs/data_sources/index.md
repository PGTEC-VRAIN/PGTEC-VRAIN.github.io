---
icon: material/database
title: Data Sources
hide:
  - toc
---

<script>
    // Hide sidebar. This script is only executed in the data sources page.
    document.addEventListener('DOMContentLoaded', function () {
        const sidebar = document.querySelector('.md-sidebar--secondary');
        if (document.querySelector('.catalog-header') && sidebar) {
            sidebar.style.display = 'none';
            sidebar.style.width = '0';
            sidebar.style.padding = '0';
            sidebar.style.margin = '0';
        }
    });
</script>

## Data Sources

<div class="catalog-header" markdown>
<div markdown>
These are the data sources that feed the PGTEC data space today. Three providers publish real-time observations through their own connector, and weather forecasts come from numerical prediction models.
</div>
</div>

<div class="grid cards cols-3" markdown>

- :material-weather-partly-cloudy: **Agencia Estatal de Meteorología (AEMET)**

    Observations of the official weather stations in the Comunitat Valenciana.

    [:octicons-arrow-right-24: Learn more](./metadata_datasources/aemet_datasource.md)

- :material-access-point: **Associació Valenciana de Meteorologia (AVAMET)**

    Observations of the densest weather station network in the region.

    [:octicons-arrow-right-24: Learn more](./metadata_datasources/avamet_datasource.md)

- :material-water-outline: **Confederación Hidrográfica del Júcar (CHJ)**

    Gauging stations, reservoirs and rain gauges of the SAIH Júcar.

    [:octicons-arrow-right-24: Learn more](./metadata_datasources/siah_datasource.md)

- :material-weather-pouring: **Open-Meteo**

    Numerical weather forecasts of several models, served from inside the data space.

    [:octicons-arrow-right-24: Learn more](./metadata_datasources/openmeteo_datasource.md)

</div>

## Summary

| Source | Type of data | Refresh | Access in the data space |
|---|---|---|---|
| AEMET | Observations | Ingested every 10 minutes | NGSI-LD, current and historical |
| AVAMET | Observations | Ingested every 10 minutes | NGSI-LD, current and historical |
| CHJ | Hydrological observations | Ingested every 10 minutes | NGSI-LD, current and historical |
| Open-Meteo | Forecasts | When a new model run is published | SmartFlow API |

Access always requires a verifiable credential with the role granted by the offer ([Participants and services](../DataSpace/participants_and_services.md)).
