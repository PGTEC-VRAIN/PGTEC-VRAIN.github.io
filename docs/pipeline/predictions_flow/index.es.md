---
title: Predicciones
---

## Visión general

Las predicciones meteorológicas proceden de los modelos numéricos de varios centros. El espacio de datos ejecuta **su propio servidor [Open-Meteo](https://open-meteo.com/)**, que mantiene una copia local de la última pasada de cada modelo, de modo que usuarios y servicios no dependen de las webs ni de los límites de peticiones de cada centro. La excepción es el modelo **HARMONIE-AROME** de AEMET, que se descarga directamente de AEMET.

| Fuente | Modelos | Cómo llega |
|---|---|---|
| Météo-France | AROME France HD (horario y cada 15 minutos) | Servidor Open-Meteo |
| DWD (Deutscher Wetterdienst) | ICON-EU | Servidor Open-Meteo |
| ECMWF (Centro Europeo de Predicción a Plazo Medio) | IFS | Servidor Open-Meteo |
| NOAA (National Oceanic and Atmospheric Administration) | GFS | Servidor Open-Meteo |
| CMC (Environment and Climate Change Canada) | GEM | Servidor Open-Meteo |
| Met Office | UK Met Office Global | Servidor Open-Meteo |
| AEMET (Agencia Estatal de Meteorología) | HARMONIE-AROME | Directamente de AEMET |

Este flujo es distinto del [flujo de datos en tiempo real](../real_time_data_flow/index.md). Las predicciones abarcan desde horas hasta varios días sobre mallas grandes, y cada pasada nueva sustituye a la anterior, así que no se guardan como entidades en un context broker. Permanecen en el servidor Open-Meteo y se convierten al formato [WeatherForecastSeries](../../SmartDataModels/WeatherForecastSeries.md) **solo cuando se piden**.

![Flujo de datos de predicción meteorológica](../images/predictions_flow.svg){ width="1200" }

## Componentes

- **Servidor Open-Meteo:** Descarga las pasadas nuevas de los siete modelos y las sirve desde su almacenamiento local. Conserva cuatro variables: temperatura del aire, precipitación, humedad relativa y velocidad del viento ([detalle](../../data_sources/metadata_datasources/openmeteo_datasource.md)). Publica además la hora de la última pasada sincronizada de cada modelo.

- **SmartFlow API:** API REST que ofrece las predicciones de todos los modelos en un formato único. Consulta el servidor Open-Meteo bajo demanda, y descarga y decodifica HARMONIE-AROME de AEMET.

- **[APISIX](https://apisix.apache.org/):** Pasarela de API del conector de VRAIN. Es el punto de entrada de las peticiones externas: comprueba la credencial verificable y la política ODRL antes de reenviar una petición a la SmartFlow API ([Control de acceso](../../DataSpace/access_control.md)).

## Etapas del flujo

1. **Sincronización:** El servidor Open-Meteo comprueba cada 5 minutos si algún centro ha publicado una pasada nueva y descarga solo los datos nuevos.

2. **Descarga de HARMONIE-AROME:** Un proceso en segundo plano de la SmartFlow API descarga cada hora la última pasada de AEMET. AEMET publica la precipitación como imágenes de colores, que se decodifican a milímetros por hora. La última pasada válida se guarda además en disco.

3. **Consulta bajo demanda:** Cuando un usuario o servicio pide una predicción, la SmartFlow API lee el punto o el área solicitados del servidor Open-Meteo, o de los datos de HARMONIE-AROME. Las respuestas se guardan en caché unos minutos.

4. **Estandarización:** El resultado se devuelve como entidades `WeatherForecastSeries`, con la hora de la pasada del modelo. Los modelos de Open-Meteo aportan precipitación y temperatura; HARMONIE-AROME aporta precipitación.

5. **Entrega:** Los datos quedan listos para simulaciones, cuadros de mando y herramientas de apoyo a la decisión.

## Operaciones de la SmartFlow API

| Operación | Qué devuelve |
|---|---|
| `GET /weather/models` | Modelos disponibles |
| `GET /weather/forecast/coordinates` | Última predicción de un modelo en el punto de malla más cercano a una coordenada |
| `GET /weather/forecast/grid` | Última predicción de un modelo en todos los puntos de malla de un área |
| `GET /weather/harmonie/status` | Estado de la última descarga de HARMONIE-AROME |

## Acceso

- **Las aplicaciones y usuarios externos** llaman a `https://apisix-vrain.pgtec-vrain-dataspace.eu/smartflow/` con una `MachineCredential` o una `ServiceCredential` con el rol `smartflow_user`. La documentación interactiva está en [smartflow-vrain.pgtec-vrain-dataspace.eu](https://smartflow-vrain.pgtec-vrain-dataspace.eu/auth).
- **Los servicios del espacio de datos** usan las predicciones dentro del clúster: TETIS llama a la SmartFlow API y Nowcast lee el servidor Open-Meteo.
