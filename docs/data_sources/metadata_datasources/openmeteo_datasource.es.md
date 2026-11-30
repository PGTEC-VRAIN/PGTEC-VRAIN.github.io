[:material-arrow-left: Volver a Fuentes de datos](../index.md){ .pg-back-button }

## Open-Meteo

[Open-Meteo](https://open-meteo.com/) es una API meteorológica de código abierto que reúne los modelos numéricos de predicción de los centros meteorológicos nacionales. El espacio de datos ejecuta **su propio servidor Open-Meteo**, que descarga cada nueva pasada de los modelos y la sirve sin depender de límites de peticiones externos.

## Modelos

| Modelo | Centro | Identificador |
|---|---|---|
| AROME France HD (horario y cada 15 minutos) | Météo-France | `meteofrance_arome_france_hd`, `meteofrance_arome_france_hd_15min` |
| ICON-EU | DWD | `dwd_icon_eu` |
| IFS | ECMWF | `ecmwf_ifs` |
| GFS | NCEP / NOAA | `ncep_gfs013` |
| GEM | Environment and Climate Change Canada | `cmc_gem_gdps_15km` |
| UK Met Office Global | Met Office | `ukmo_global_deterministic_10km` |

## Variables

| Variable | Identificador | Unidad |
|---|---|---|
| Temperatura del aire a 2 m | `temperature_2m` | °C |
| Precipitación | `precipitation` | mm |
| Humedad relativa a 2 m | `relative_humidity_2m` | % |
| Velocidad del viento a 10 m | `wind_speed_10m` | km/h |

## Acceso en el espacio de datos

Nowcast y la [SmartFlow API](https://smartflow-vrain.pgtec-vrain-dataspace.eu/auth), que es la que usa TETIS, leen este servidor ([flujo de datos de predicciones](../../pipeline/predictions_flow/index.md)). La SmartFlow API devuelve las predicciones en un formato único (`WeatherForecastSeries`) y añade el modelo **HARMONIE-AROME** (precipitación) de AEMET, tomado directamente de AEMET.

!!! note "Predicciones, no avisos"

    Son salidas de modelos numéricos y tienen incertidumbre. Los avisos meteorológicos oficiales son los que publica AEMET.
