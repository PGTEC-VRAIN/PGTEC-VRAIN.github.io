[:material-arrow-left: Back to Data Sources](../index.md){ .pg-back-button }

## Open-Meteo

[Open-Meteo](https://open-meteo.com/) is an open-source weather API that gathers the numerical weather prediction models of national meteorological centres. The data space runs **its own Open-Meteo server**, which downloads each new model run and serves it without depending on external request limits.

## Models

| Model | Centre | Identifier |
|---|---|---|
| AROME France HD (hourly and 15 minutes) | Météo-France | `meteofrance_arome_france_hd`, `meteofrance_arome_france_hd_15min` |
| ICON-EU | DWD | `dwd_icon_eu` |
| IFS | ECMWF | `ecmwf_ifs` |
| GFS | NCEP / NOAA | `ncep_gfs013` |
| GEM | Environment and Climate Change Canada | `cmc_gem_gdps_15km` |
| UK Met Office Global | Met Office | `ukmo_global_deterministic_10km` |

## Variables

| Variable | Identifier | Unit |
|---|---|---|
| Air temperature at 2 m | `temperature_2m` | °C |
| Precipitation | `precipitation` | mm |
| Relative humidity at 2 m | `relative_humidity_2m` | % |
| Wind speed at 10 m | `wind_speed_10m` | km/h |

## Access in the data space

Nowcast and the [SmartFlow API](https://smartflow-vrain.pgtec-vrain-dataspace.eu/auth), which TETIS uses, read this server ([predictions data flow](../../pipeline/predictions_flow/index.md)). The SmartFlow API returns the forecasts in a single format (`WeatherForecastSeries`) and adds the AEMET **HARMONIE-AROME** model (precipitation), taken directly from AEMET.

!!! note "Forecasts, not warnings"

    These are outputs of numerical models and carry uncertainty. The official weather warnings are the ones published by AEMET.
