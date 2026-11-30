## Modelo StreamFlow
Esta sección presenta una propuesta de nuevo **Smart Data Model** para representar **información hidrológica** de la *Confederación Hidrográfica del Júcar (CHJ)*.  
El objetivo es estandarizar la recogida, integración e intercambio de datos de **caudales y embalses** en el proyecto **PGTEC**. En concreto, se almacenan tres tipos de datos hidrológicos:

- [Datos de aforos](https://saih.chj.es/mapa-aforos)
- [Datos de precipitación](https://saih.chj.es/mapa-lluvias)
- [Datos de embalses](https://saih.chj.es/mapa-embalses) 

Así, el modelo propuesto sirve para estandarizar distintos datos climáticos, todos procedentes de la CHJ.

### Propósito

El modelo **StreamFlow** ofrece una estructura unificada para representar variables hidrológicas en tiempo real e históricas de las estaciones de la CHJ.  
Al alinearse con la ontología de los **Smart Data Models de FIWARE**, garantiza la **interoperabilidad semántica** con otros conjuntos de datos ambientales y meteorológicos del proyecto.

### Principales variables

| Parámetro | Descripción | Unidad |
|:-----------|:-------------|:------:|
| **Inflow** | Volumen de agua que entra | m³/s |
| **Outflow** | Volumen de agua que sale | m³/s |
| **Water Level** | Cota de la superficie del río o embalse | m |
| **Volume** | Agua total almacenada en el embalse | m³ |
| **Filling Percentage** | Porcentaje de llenado calculado (0,0 a 1,0) |	% |	
| **Water Flow** | Caudal en un punto concreto | m³/s |	
| **Stream Flow** | Caudal de un cauce o afluente concreto | m³/s |	
| **Sediment Flow**	| Tasa de transporte de sedimentos en el agua | kg/s |
| **Precipitation**	| Cantidad de agua en 1 hora | mm/s |

Estas variables son críticas para el modelado hidrológico, la gestión de recursos hídricos y la integración con herramientas de simulación como **TETIS**. Se usan para obtener las condiciones iniciales de las cuencas de interés, que forman parte de los datos de entrada de TETIS. El resto de datos necesarios para entrenar TETIS son las predicciones procedentes de otras fuentes como Open-Meteo. Para saber cómo se obtienen las predicciones de los distintos modelos climáticos, consulta el [flujo de datos de predicciones](../pipeline/predictions_flow/index.md).

### Definición del modelo

La entidad **StreamFlow** propuesta introduce los atributos y metadatos necesarios para armonizar los **datos hidrológicos de la CHJ** con el ecosistema FIWARE.  
Permite gestionar la información de contexto con el **Orion Context Broker**, con ingesta en tiempo real y almacenamiento en **TimeScaleDB**, una base de datos PostgreSQL para series temporales que permite historificar los datos en tiempo real para usos futuros como cuadros de mando o el entrenamiento de nuevos modelos climáticos. Más información sobre el flujo en tiempo real en la [sección de flujo de datos](https://pgtec-vrain.github.io/pipeline/).

### Repositorio

La implementación del modelo en Python está en este repositorio de GitHub:

> 🔗 [**GitHub – Definición del modelo StreamFlow**](https://github.com/PGTEC-VRAIN/WorkflowPTGEC/blob/juan/tetis/hydrographic_models.py)
