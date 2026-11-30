# ¿Qué es PGTEC?
## ¿Qué es PGTEC?

PGTEC es un espacio de datos de <strong>clima</strong> y <strong>meteorología</strong> que apoya la alerta temprana y la gestión del riesgo ante <strong>emergencias</strong> climáticas. Conecta proveedores de datos, usuarios y servicios digitales mediante estándares compartidos, reglas de gobernanza y componentes interoperables.

En lugar de ser una única plataforma de datos, PGTEC se concibe como un espacio compartido donde varias organizaciones pueden publicar, consultar y reutilizar datos con estándares técnicos y reglas de gobernanza comunes.

El proyecto combina:

- Predicciones climáticas y meteorológicas de varios modelos numéricos y proveedores.
- Información hidrológica y de riesgo que alimenta sistemas de alerta temprana.
- Una infraestructura interoperable basada en tecnologías FIWARE, Smart Data Models y componentes de espacios de datos.

### ¿Por qué un espacio de datos y no solo una plataforma?

Las plataformas de datos tradicionales suelen pertenecer a una sola organización y exponen sus propias API y formatos. Un espacio de datos añade otros conceptos:

- Gobernanza compartida en lugar de un único propietario.
- Modelos de datos y API comunes que reducen los costes de integración.
- Mecanismos de confianza e identidad para controlar quién accede a qué.
- La posibilidad de conectar varias plataformas en lugar de sustituirlas.

En el contexto europeo, los espacios de datos se impulsan como forma de compartir datos entre organizaciones de manera segura y soberana, especialmente en ámbitos como las ciudades inteligentes, la movilidad y los servicios climáticos.

PGTEC aplica estas ideas a la gestión de emergencias climáticas.

## Arquitectura general de PGTEC

A muy alto nivel, PGTEC puede verse como cuatro capas:

1. <strong>Fuentes de datos</strong>  
   Las observaciones proceden de AEMET, AVAMET y la Confederación Hidrográfica del Júcar. Las predicciones meteorológicas proceden de un servidor Open-Meteo propio del espacio de datos y de AEMET HARMONIE-AROME.

2. <strong>Ingesta y procesado de datos</strong>  
   Tareas programadas recogen los datos periódicamente, los transforman con Smart Data Models y los preparan para almacenarlos y ofrecerlos como servicio.

3. <strong>Gestión del contexto y almacenamiento</strong>  
   Las entidades armonizadas se guardan en un FIWARE Context Broker con persistencia histórica, lo que permite consultas en tiempo real y análisis de series temporales para aprendizaje automático y modelos hidrológicos.

4. <strong>Servicios y aplicaciones</strong>  
   Servicios FastAPI exponen los datos procesados mediante API REST y alimentan cuadros de mando y modelos, como TETIS Dashboard, Water4Cast, Hidris y Nowcast.

Sobre estas capas, una **capa de gobernanza** decide quién puede usar qué: el conector de cada participante comprueba las credenciales verificables, las listas de confianza y las políticas ODRL antes de que una petición llegue a un servicio, y un Marketplace central permite a los proveedores publicar ofertas y a los consumidores adquirirlas ([Arquitectura del espacio de datos](../DataSpace/arquitecture.md)).

## Tecnologías

PGTEC se apoya en varias tecnologías clave que aparecen a lo largo de la documentación:

- <strong>FIWARE Context Broker</strong>    
  Gestiona la información de contexto y expone API NGSI-LD; es el registro central de entidades del espacio de datos.

- <strong>Smart Data Models</strong>    
  Proporcionan un esquema común para variables climáticas, indicadores hidrológicos y entidades de riesgo, de modo que los datos de distintas fuentes se puedan comparar y combinar.

- <strong>FIWARE Data Space Connector</strong>    
  Componente que ejecuta cada participante para autenticar peticiones con credenciales verificables, aplicar políticas ODRL y exponer sus datos y servicios (consulta [Arquitectura](../DataSpace/arquitecture.md)).

- <strong>Identificadores descentralizados (DID)</strong>  
  Identifican de forma única organizaciones, servicios o componentes de manera autosoberana, sin depender de una autoridad central. Las organizaciones pueden usar cualquier método DID, aunque se recomienda did:web; did:key se usa para personas. Hay herramientas basadas en Docker para generar documentos DID.

!!! Tip "Más información"

    Si quieres entrar en los detalles técnicos tras esta introducción:

    - Consulta [Flujo de datos](../pipeline/index.md) para ver el proceso de ingesta de extremo a extremo.
    - Consulta [Smart Data Models](../SmartDataModels/index.md) para los esquemas de entidades del proyecto.
    - Consulta [Espacio de datos](../DataSpace/index.md) para la arquitectura, la gobernanza y el modelo de confianza.
