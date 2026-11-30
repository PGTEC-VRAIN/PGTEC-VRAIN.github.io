## Modelo WeatherForecastSeries
El Smart Data Model **WeatherForecastSeries** es una **ampliación del modelo oficial** [WeatherForecast](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherForecast/schema.json) de la iniciativa Smart Data Models de FIWARE.  
Su objetivo principal es representar **series temporales de predicción** (en lugar de una única predicción) en una sola entidad.


### Principales cambios

- **Atributos en forma de vector**  
  La mayoría de los tipos de variable del modelo `WeatherForecast` original se han convertido en **vectores de su tipo base**.  
  Así el modelo almacena **varios valores previstos** (temperatura, viento, precipitación…) de **distintos instantes** para un mismo punto.

- **Definiciones integradas**  
  Algunas variables que se referenciaban de [Weather-Commons](https://smart-data-models.github.io/dataModel.Weather/weather-schema.json#/definitions/Weather-Commons) se definen ahora **dentro del esquema WeatherForecastSeries**, lo que lo hace más autocontenido y fácil de usar.

- **Nuevo atributo `timestamps`**  
  La propiedad `timestamps` indica el **instante exacto de predicción** de cada valor de los vectores.  
  Así cada parámetro previsto se asocia directamente a su hora de validez, lo que simplifica el análisis temporal.

### Propósito y ventajas

Este modelo agrupa **series completas de predicción** (horarias o diarias) en un **único objeto JSON**, reduciendo la redundancia y mejorando la eficiencia de las consultas.

En **PGTEC** se usa para:

- Almacenar **predicciones meteorológicas** de distintas fuentes, como AEMET y Open-Meteo.  
- Proporcionar esas predicciones estandarizadas como entrada del **modelo hidrológico TETIS**, con un formato común y alineadas en el tiempo.  
- Facilitar la **interoperabilidad** entre API, flujos de Airflow y cuadros de mando.

### Ejemplo de entidad

Ejemplo de entidad `WeatherForecastSeries` con predicciones cada 3 horas para una ubicación:

```json
{
  "id": "WeatherForecastSeries:Valencia:2025-03-01",
  "type": "WeatherForecastSeries",
  "location": {
    "type": "Point",
    "coordinates": [-0.3763, 39.4699]
  },
  "timestamps": [
    "2025-03-01T00:00:00Z",
    "2025-03-01T03:00:00Z",
    "2025-03-01T06:00:00Z"
  ],
  "temperature": [14.5, 13.8, 13.1],
  "precipitation": [0.0, 0.2, 1.1],
  "windSpeed": [3.4, 2.8, 4.1],
  "relativeHumidity": [65, 70, 72],
  "source": "AEMET",
  "address": {
    "addressLocality": "Valencia",
    "addressCountry": "ES"
  },
  "dateIssued": "2025-03-01T00:00:00Z",
  "validFrom": "2025-03-01T00:00:00Z",
  "validTo": "2025-03-01T06:00:00Z"
}
```
