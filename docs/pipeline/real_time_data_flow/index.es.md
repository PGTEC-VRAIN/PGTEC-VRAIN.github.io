---
title: Datos en tiempo real
---

## Visión general

Este flujo reúne datos climáticos de organismos e instituciones que ofrecen información en tiempo real o casi real. Los organismos con datos en tiempo real relevantes para PGTEC, por su ámbito, son:

- [AEMET](../../data_sources/metadata_datasources/aemet_datasource.md) (Agencia Estatal de Meteorología)
- [CHJ](../../data_sources/metadata_datasources/siah_datasource.md) Confederación Hidrográfica del Júcar
- [AVAMET](../../data_sources/metadata_datasources/avamet_datasource.md) (Associació Valenciana de Meteorologia)

Para compartir datos de forma efectiva en el espacio de datos no basta con recopilar información: los datos deben actualizarse continuamente, expresarse en un formato estándar y ser fácilmente accesibles para distintas organizaciones y aplicaciones.

Por eso se define un flujo estructurado con varias etapas consecutivas, desde la adquisición en origen hasta el almacenamiento y la distribución en el espacio de datos. Así cada conjunto de datos sigue un proceso coherente de recogida, traducción, estandarización, gestión y persistencia histórica.

### Componentes del flujo

Estos son los componentes o servicios que implementan el flujo en tiempo real.

- **[Airflow](https://airflow.apache.org/):** Herramienta de orquestación que programa y automatiza las tareas de recogida de datos. Ejecuta periódicamente scripts que consultan API o descargan ficheros de las distintas fuentes, lo que permite obtener datos casi en tiempo real a intervalos regulares y responder pronto a fenómenos adversos.

- **[Orion-LD (Context Broker)](https://fiware-orion.readthedocs.io/en/master/):** Context Broker que guarda en formato JSON-LD los datos en tiempo real generados por Airflow. Cada dato nuevo se escribe en Orion-LD y actualiza los valores de las entidades. Es el componente central del flujo.

- **[TimeScaleDB](https://github.com/timescale/timescaledb/blob/main/README.md):** Solución de [TigerData](https://www.tigerdata.com/) para datos temporales y espaciales, ya que también se necesita información histórica para generar mapas o entrenar modelos predictivos. Es una extensión de PostgreSQL preparada para series temporales. Orion-LD inserta los datos en ella y conserva los valores antes de que los sobrescriban las nuevas actualizaciones, mediante TROE (Temporal Representation of Entities), soportado de forma nativa.

- **[Mintaka](https://hub.docker.com/r/fiware/mintaka):** Permite consultar eficientemente los datos históricos de TimeScaleDB y los devuelve en formato NGSI-LD.

- **[APISIX](https://apisix.apache.org/):** Pasarela de API que actúa como punto de entrada único a los servicios del espacio de datos. Gestiona la autenticación, la autorización y el encaminamiento, de modo que solo usuarios o servicios autorizados lleguen a los componentes internos. Forma parte del Fiware Data Space Connector.

### Etapas del flujo

El ciclo de vida del dato tiene varias etapas, desde su distribución en distintas fuentes hasta su incorporación al ecosistema tras un proceso ETL (extraer, transformar y cargar) que lo limpia y estandariza:

- **Recogida:** Los datos se recogen periódicamente, sobre todo mediante API REST, aunque algunos proceden de descargas directas desde páginas web. El proceso se automatiza con Apache Airflow, que mediante DAG (grafos acíclicos dirigidos) en Python define dependencias, programa la ejecución (por ejemplo, cada hora) y asegura actualizaciones regulares y fiables.

- **Estandarización y traducción:** Cada fuente usa variables y formatos distintos, así que hay que unificar nombres, unidades y estructuras. Tras la descarga, los scripts traducen los datos a los modelos comunes de los Smart Data Models de FIWARE. Más información en [Smart Data Models](../../SmartDataModels/index.md).

- **Gestión de contexto y distribución:** El Context Broker Orion-LD gestiona los datos estandarizados y los distribuye en formato JSON-LD, para que múltiples aplicaciones los consuman de forma coherente.

- **Persistencia histórica y analítica:** Por último, Orion-LD guarda los datos en una base de datos de series temporales mediante TROE. Así se construyen registros completos que permiten a participantes como el IIAMA entrenar modelos de aprendizaje automático y profundo, clave para predecir y detectar pronto fenómenos climáticos adversos.


El siguiente diagrama muestra el recorrido de los datos entre los componentes y sus interacciones.

![Diagrama del flujo de datos en tiempo real](../images/real_time_flow.png){ width="1200" }

Como se ve en la imagen, los datos históricos se guardan en TimeScaleDB y se consultan con Mintaka, diseñado para hacer consultas optimizadas. Los datos actuales se piden directamente a Orion-LD. Según el dato necesario, hay que dirigirse a uno u otro componente.
