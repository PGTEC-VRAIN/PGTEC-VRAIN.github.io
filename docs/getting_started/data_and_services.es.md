# Datos y servicios
## Datos y servicios en PGTEC
Esta página responde a la pregunta:

<strong>¿Qué ofrece PGTEC en la práctica?</strong>

PGTEC reúne información climática, hidrológica y de riesgo, la procesa mediante un flujo común y la expone como servicios interoperables que pueden reutilizar distintas aplicaciones.

## Fuentes de datos

La descripción detallada de cada fuente está en la sección [Fuentes de datos](../data_sources/index.md). Aquí se resumen las categorías principales:

- <strong>Modelos numéricos de predicción meteorológica</strong>    
  Las predicciones de AROME, ICON-EU, IFS, GFS, GEM y del modelo de la Met Office proceden del servidor Open-Meteo del espacio de datos, y HARMONIE-AROME procede de AEMET.

- <strong>Observaciones nacionales y regionales</strong>   
  AEMET, AVAMET y la Confederación Hidrográfica del Júcar aportan observaciones locales necesarias para validar o complementar la información modelada.

Cada fuente se asocia a uno o varios Smart Data Models, de modo que variables como la temperatura, la precipitación o el caudal comparten la misma estructura sea cual sea el proveedor original.

### Del dato en bruto a las entidades de contexto

La transformación de ficheros o API externas en entidades de PGTEC sigue estos pasos:

1. <strong>Obtención</strong>   
   Tareas programadas llaman periódicamente a las API externas o descargan ficheros de cada proveedor.

2. <strong>Transformación</strong>   
   Scripts de Python convierten la entrada en bruto en entidades que siguen los Smart Data Models, incluyendo coordenadas, rejillas temporales, unidades y metadatos.

3. <strong>Carga en el Context Broker</strong>   
   Las entidades transformadas se envían a un FIWARE Context Broker, donde se pueden consultar mediante una interfaz NGSI-LD común.

4. <strong>Almacenamiento histórico</strong>   
   Las extensiones históricas guardan las series temporales para que modelos y cuadros de mando accedan tanto a la situación actual como a su evolución.

## Servicios

Una vez armonizados y almacenados los datos en el Context Broker, PGTEC permite varios tipos de servicios:

- <strong>API de datos como servicio</strong>    
  Endpoints FastAPI exponen subconjuntos de datos para casos concretos, por ejemplo predicciones climáticas para un punto o una cuenca. Se pueden llamar desde aplicaciones externas o cuadros de mando.

- <strong>Apoyo al modelado hidrológico</strong>    
  El flujo de PGTEC alimenta la configuración del modelo hidrológico TETIS: el usuario elige fuentes y ubicaciones desde un cuadro de mando, que activa la lógica FastAPI subyacente.

- <strong>Alerta temprana e indicadores de riesgo</strong>    
  Combinando información meteorológica e hidrológica, PGTEC puede calcular indicadores de riesgo de inundación o sequía para los procesos de alerta temprana.

- <strong>Experimentación e investigación</strong>    
  Como los datos se exponen de forma estandarizada, se pueden reutilizar en aprendizaje automático, downscaling o modelado de impactos sin volver a implementar la ingesta en cada proyecto.

!!! Tip "Más información"

    Si te interesan sobre todo los contenidos que ofrece PGTEC:

    - Empieza por [Fuentes de datos](../data_sources/index.md) para ver cada proveedor y variable en detalle.
    - Continúa con [Smart Data Models](../SmartDataModels/index.md) para entender cómo se estructuran las entidades.
