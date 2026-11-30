---
icon: material/database
title: Fuentes de datos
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

## Fuentes de datos

<div class="catalog-header" markdown>
<div markdown>
Estas son las fuentes que alimentan hoy el espacio de datos de PGTEC. Tres proveedores publican observaciones en tiempo real con su propio conector, y las predicciones meteorológicas proceden de modelos numéricos.
</div>
</div>

<div class="grid cards cols-3" markdown>

- :material-weather-partly-cloudy: **Agencia Estatal de Meteorología (AEMET)**

    Observaciones de las estaciones meteorológicas oficiales de la Comunitat Valenciana.

    [:octicons-arrow-right-24: Más información](./metadata_datasources/aemet_datasource.md)

- :material-access-point: **Associació Valenciana de Meteorologia (AVAMET)**

    Observaciones de la red de estaciones meteorológicas más densa de la región.

    [:octicons-arrow-right-24: Más información](./metadata_datasources/avamet_datasource.md)

- :material-water-outline: **Confederación Hidrográfica del Júcar (CHJ)**

    Aforos, embalses y pluviómetros del SAIH Júcar.

    [:octicons-arrow-right-24: Más información](./metadata_datasources/siah_datasource.md)

- :material-weather-pouring: **Open-Meteo**

    Predicciones numéricas de varios modelos, servidas desde el propio espacio de datos.

    [:octicons-arrow-right-24: Más información](./metadata_datasources/openmeteo_datasource.md)

</div>

## Resumen

| Fuente | Tipo de dato | Actualización | Acceso en el espacio de datos |
|---|---|---|---|
| AEMET | Observaciones | Ingesta cada 10 minutos | NGSI-LD, actual e histórico |
| AVAMET | Observaciones | Ingesta cada 10 minutos | NGSI-LD, actual e histórico |
| CHJ | Observaciones hidrológicas | Ingesta cada 10 minutos | NGSI-LD, actual e histórico |
| Open-Meteo | Predicciones | Cuando se publica una nueva pasada del modelo | SmartFlow API |

El acceso requiere siempre una credencial verificable con el rol que concede la oferta ([Participantes y servicios](../DataSpace/participants_and_services.md)).
