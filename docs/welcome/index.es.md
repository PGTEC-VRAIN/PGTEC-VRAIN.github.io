---
icon: material/hand-wave-outline
title: Bienvenida
---

Este sitio es el centro de **documentación** del proyecto **PGTEC**.

## Cómo funciona PGTEC

Las observaciones y las predicciones meteorológicas entran en el espacio de datos, donde cada participante las comparte con modelos de datos y reglas de acceso comunes. Los servicios las convierten en información para la toma de decisiones.

![De las fuentes de datos a las decisiones en PGTEC](images/ecosystem.svg){ width="1200" }

La visión técnica está en la [arquitectura del espacio de datos](../DataSpace/arquitecture.md).

## Sobre PGTEC

Tras las graves consecuencias de las inundaciones de la DANA de 2024 en la provincia de Valencia, PGTEC tiene como objetivo desarrollar una plataforma de prevención y gestión de emergencias climáticas, con herramientas avanzadas para recopilar, analizar y modelar datos ambientales y climáticos. La solución se integra en espacios de datos interoperables, de modo que administraciones públicas, organismos de gestión de emergencias y empresas del sector climático puedan acceder a información en tiempo real para decidir.

El proyecto forma parte de la convocatoria de espacios de datos sectoriales del Centro de Referencia de Espacios de Datos [(CRED)](https://cred.digital.gob.es/inicio), del Ministerio para la Transformación Digital y de la Función Pública, dentro del programa de productos y servicios.

### Plataforma
La plataforma contribuirá a la **digitalización** del sector de la resiliencia climática y la gestión de emergencias, impulsando la creación de **productos** y **servicios basados en datos** alineados con los principios de la **Estrategia Europea de Datos** y del Plan de Recuperación, Transformación y Resiliencia.

### Sectores beneficiarios
- Gestión de emergencias y protección civil
- Medio ambiente y cambio climático
- Administración pública y ciudades inteligentes
- Movilidad y logística

### Tecnologías

Para garantizar la interoperabilidad, la confianza y la seguridad del espacio de datos, el proyecto integra varias tecnologías clave. Las principales son:

- **API:** Se utilizan API públicas y privadas para recopilar datos de los organismos climáticos, junto con API REST diseñadas específicamente para el proyecto.

- **Gemelos digitales:** Los participantes aportan modelos hidrológicos e hidráulicos que se alimentan con datos y proporcionan predicciones para prevenir emergencias climáticas, como [TETIS Dashboard](https://tetis-dashboard-iiama.pgtec-vrain-dataspace.eu/) y [Hidris](https://hidris-vrain.pgtec-vrain-dataspace.eu/). Otros aportan cuadros de mando y mapas interactivos para explorar escenarios reales y futuros, como [Water4Cast](https://water4cast-dashboard-iiama.pgtec-vrain-dataspace.eu/), del IIAMA.

- **Smart Data Models:** Esquemas de datos que crean una ontología común para estandarizar todos los datos del espacio de datos en formato JSON-LD. Más información en la [sección de Smart Data Models](../SmartDataModels/index.md).

- **Espacios de datos:** Siguiendo los desarrollos de Fiware para espacios de datos, el objetivo es implantar un espacio de datos fiable, interoperable y federado que aporte valor a la ciudadanía y a la administración cuando deciden con datos ante una emergencia climática. Destacan el Trust Anchor, que registra las organizaciones admitidas y es la raíz de confianza de todas las credenciales, y un Marketplace central donde los proveedores publican ofertas gobernadas.

- **Credenciales verificables:** El acceso se basa en credenciales verificables que siguen estándares europeos (OID4VC). Cada participante emite credenciales a sus propios usuarios, que pueden guardarlas en una cartera móvil como [Lissi Wallet](https://www.lissi.id/) o, si tienen certificado digital, en una cartera custodiada. Los servicios solo aceptan una credencial si su emisor está registrado en el Trust Anchor y las políticas del proveedor lo permiten.

- **Infraestructura nativa en la nube:** Todos los componentes se ejecutan como contenedores en Kubernetes y se describen como código con Terraform. El espacio de datos se diseñó para la nube (AWS) y actualmente funciona en un clúster k3s en la UPV, con dominios públicos y certificados de Let's Encrypt, lo que lo mantiene portable entre entornos. El proyecto cuenta con la colaboración de las empresas [Kanzo-Tech](https://kanzo.site/) y [Think-IT](https://think-it.io/) para la migración a la nube. Consulta [Despliegue](../DataSpace/deployment.md).

### Fuentes de datos

PGTEC combina observaciones en tiempo real, con especial atención a la Comunitat Valenciana tras la DANA, y predicciones de varios modelos meteorológicos.

**Observaciones.** Cada proveedor participa en el espacio de datos con su propio conector.

| Proveedor | Datos |
|---|---|
| [Agencia Estatal de Meteorología (AEMET)](https://www.aemet.es/es/portada) | Observaciones de estaciones meteorológicas y radar |
| [Associació Valenciana de Meteorologia (AVAMET)](https://www.avamet.org/mxo-meteoxarxaonline.html) | Observaciones de su red de estaciones, la más densa de la región |
| [Confederación Hidrográfica del Júcar (CHJ)](https://www.chj.es/es-es/Paginas/Home.aspx) | SAIH Júcar: aforos, embalses y pluviómetros |

**Predicciones.** Proceden de un servidor [Open-Meteo](https://open-meteo.com/) que se ejecuta dentro del espacio de datos y de AEMET.

| Modelo | Producido por |
|---|---|
| AROME | [Météo-France](https://meteofrance.com/) |
| ICON-EU | [Deutscher Wetterdienst (DWD)](https://www.dwd.de/DE/Home/home_node.html) |
| IFS | [Centro Europeo de Predicción a Plazo Medio (ECMWF)](https://www.ecmwf.int/) |
| GFS | [National Oceanic and Atmospheric Administration (NOAA)](https://www.noaa.gov/) |
| GEM | [Environment and Climate Change Canada](https://www.canada.ca/en/environment-climate-change.html) |
| Modelos de la Met Office | [Met Office](https://www.metoffice.gov.uk/) |
| HARMONIE-AROME | [AEMET](https://www.aemet.es/es/portada) |

### Servicios ofrecidos

Actualmente PGTEC ofrece en el espacio de datos los siguientes servicios:

- **Modelo hidrológico [(TETIS)](https://iiama.webs.upv.es/en/technology-transfer/software/tetis/):** Un **modelo de simulación** distribuido del ciclo hidrológico y de sedimentos que divide la cuenca en celdas regulares y usa parámetros con base física. Al ser un modelo integral, aborda procesos de **inundación** y erosión (con resolución temporal de minutos u horas) y problemas de recursos hídricos (resolución diaria). Incluye además un robusto algoritmo de **calibración automática** de los parámetros efectivos y de las variables de estado iniciales, que simplifica mucho su aplicación práctica.

- **[TETIS Dashboard:](https://tetis-dashboard-iiama.pgtec-vrain-dataspace.eu/)** Un mapa interactivo con las predicciones de inundación del modelo TETIS según la lluvia prevista por varios modelos meteorológicos, alertas por colores, simulaciones de tormentas históricas y definidas por el usuario, y las observaciones en tiempo real del espacio de datos (AEMET, AVAMET, CHJ) en el mismo mapa.

- **[Water4Cast APP](https://water4cast-dashboard-iiama.pgtec-vrain-dataspace.eu/):** Aplicación desarrollada por el IIAMA como sistema de visualización y apoyo a la decisión para predecir variables e indicadores relevantes en la gestión eficiente de sistemas de recursos hídricos y cuencas. El caso de estudio es la cuenca del Júcar, la principal de la Comunitat Valenciana.

- **[Hidris:](https://hidris-vrain.pgtec-vrain-dataspace.eu/)** Plataforma desarrollada por VRAIN para simular inundaciones en 2D (ANUGA) en un clúster de computación de altas prestaciones, con un catálogo de modelos del terreno e indicadores de impacto. Puede recibir hidrogramas de TETIS.

- **[Nowcast:](https://nowcast-vrain.pgtec-vrain-dataspace.eu/)** Predicción de lluvia a muy corto plazo que combina el radar y los pluviómetros de AEMET, los pluviómetros de AVAMET y modelos numéricos.

- **[SmartFlow API:](https://smartflow-vrain.pgtec-vrain-dataspace.eu/auth)** Predicciones meteorológicas de varios modelos en un formato único, para aplicaciones y para máquinas.

Consulta [Participantes y servicios](../DataSpace/participants_and_services.md) para ver la lista completa, quién ofrece cada uno y cómo acceder.

Está previsto que la Universidad de León comparta en el futuro el modelo de predicción de incendios forestales que ha desarrollado. Cualquier otro participante que se una como proveedor de servicios se incorporará igualmente.

<div style="text-align: center; width: 560px; margin: 0 auto;">
    
    <img 
        src="../../welcome/images/dana.png" 
        alt="Imagen de l'Horta Sud (Valencia) inundada tras la DANA del 29 de octubre de 2024" 
        style="display: block; margin: 0 auto; max-width: 100%; height: auto;" 
        width="560" 
    />
    
    <h3 style="margin-top: 10px; font-size: 1.1em;">L'Horta Sud (Valencia) inundada tras la DANA del 29 de octubre de 2024</h3>
    
</div>


!!! Tip "Siguientes pasos"

    Pulsa **Primeros pasos** en la barra de navegación inferior para avanzar a la siguiente sección.

    *Puedes usar los botones de la barra inferior para ir a la página anterior o siguiente, o saltar a una sección con las barras laterales.*
