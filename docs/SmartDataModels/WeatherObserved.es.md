## Modelo WeatherObserved
El Smart Data Model **WeatherObserved** representa las observaciones meteorológicas en tiempo real del proyecto **PGTEC**.  
Sigue la definición oficial de FIWARE sin modificaciones estructurales, lo que garantiza la compatibilidad e interoperabilidad con otros sistemas basados en FIWARE.

Es el marco estándar para integrar los **datos en tiempo real** de varias fuentes externas:

- [**AEMET**](https://www.aemet.es/es/portada) — Agencia Estatal de Meteorología
- [**CHJ**](https://www.chj.es/es-es/Paginas/Home.aspx) — Confederación Hidrográfica del Júcar 
- [**AVAMET**](https://www.avamet.org/) — Associació Valenciana de Meteorologia

Al adoptar el esquema *WeatherObserved*, todos los datos entrantes se armonizan en una **estructura común**, con nombres de variables, unidades y metadatos coherentes en todo el ecosistema.

### Principales variables

La tabla recoge las variables más importantes del proyecto PGTEC:

| **Descripción** | **Atributo FIWARE** | **Unidad** |
|:------------------------------------|:--------------------:|:--------------------|
| Precipitación                       | `precipitation`      | mm, l/m²            |
| Temperatura del aire                | `temperature`        | °C                  |
| Humedad relativa                    | `relativeHumidity`   | %                   |
| Espesor de nieve                    | `snowHeight`         | mm                  |
| Velocidad del viento                | `windSpeed`          | m/s, km/h           |


### Papel en PGTEC

En **PGTEC**, el modelo *WeatherObserved* se usa sobre todo para la ingesta de **datos meteorológicos en tiempo real**. Así se obtiene una capa de datos unificada e interoperable que integra los **flujos de Airflow**, los **servicios FastAPI** y **TETIS Dashboard**, donde los usuarios pueden visualizar o pedir las últimas observaciones estandarizadas.
