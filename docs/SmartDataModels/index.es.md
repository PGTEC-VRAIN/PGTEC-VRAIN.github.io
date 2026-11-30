---
icon: material/puzzle-outline
title: Smart Data Models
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

## Visión general

La iniciativa **Smart Data Models**, liderada por la Fundación FIWARE, ofrece un conjunto de modelos de datos abiertos e interoperables que promueven estándares comunes de intercambio. Definen la estructura, la semántica y las unidades de las principales variables ambientales y urbanas, para que los datos se puedan reutilizar y entender en múltiples plataformas y aplicaciones.

En PGTEC, adoptar los Smart Data Models es clave para integrar datos de fuentes ambientales y meteorológicas diversas. El proyecto armoniza y traduce conjuntos de datos heterogéneos, de distintos organismos y sistemas de monitorización, a un formato unificado que facilita la interoperabilidad, el intercambio y el análisis. Con esquemas FIWARE estandarizados, variables como la temperatura, la precipitación o la humedad relativa se representan igual sea cual sea su origen. Esta armonización facilita el entrenamiento del modelo hidrológico TETIS con distintas fuentes, como Open-Meteo o AEMET, y permite un análisis más preciso y mejores decisiones.

### Smart Data Models de PGTEC

Para ello, PGTEC implementa y amplía varios Smart Data Models adaptados a las necesidades del proyecto. Los principales son *WeatherObserved*, que armoniza los **datos meteorológicos en tiempo real** de distintos organismos; WeatherForecastSeries, una ampliación del modelo WeatherForecast de FIWARE para las **predicciones meteorológicas**; y *StreamFlow*, un modelo nuevo para representar *variables hidrológicas* como los caudales y aforos de la Confederación Hidrográfica del Júcar (CHJ).

Se han diseñado, por tanto, tres Smart Data Models, cada uno centrado en un tipo de fuente: datos en tiempo real, predicciones de modelos climáticos y datos hidrológicos.

- **[WeatherObserved](WeatherObserved.md):** Modelo de datos de Fiware con el que se traducen todos los datos en tiempo real. Más información en el [esquema JSON](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/schema.json). Se usa para fuentes como:

  - AEMET: Agencia Estatal de Meteorología
  - CHJ: Confederación Hidrográfica del Júcar
  - AVAMET: Associació Valenciana de Meteorologia

- **[WeatherForecastSeries](WeatherForecastSeries.md):** Ampliación del modelo [WeatherForecast](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherForecast/schema.json) adaptada a series temporales. Más información en el [esquema JSON](https://github.com/PGTEC-VRAIN/SmartFlow/blob/main/SmartFlowAPI/SmartDataModels/WeatherForcastSeries/schema.json).

- **[StreamFlow](StreamFlow.md):** Nuevo modelo centrado en los datos hidrometeorológicos de la CHJ. Estandariza variables como aforos y caudales en un formato coherente con la ontología de los Smart Data Models de FIWARE. Para conocer su estructura, visita [GitHub](https://github.com/PGTEC-VRAIN/WorkflowPTGEC/blob/juan/tetis/hydrographic_models.py).

![Imagen de Smart Data Models](images/logo_smd.png){ width="400" style="display:block; margin:auto;" }
