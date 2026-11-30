---
icon: material/hand-wave-outline
title: Welcome
---

This site serves as a comprehensive **documentation** hub for the **PGTEC** project.  

## How PGTEC works

Observations and weather forecasts enter the data space, where every participant shares them under common data models and access rules. Services turn them into information for decision-making.

![From data sources to decisions in PGTEC](images/ecosystem.svg){ width="1200" }

The technical view is in the [data space architecture](../DataSpace/arquitecture.md).

## About PGTEC

Following the terrible consequences of the 2024 DANA floods in the province of Valencia, PGTEC aims to develop a platform for climate emergency prevention and management, providing advanced tools for the collection, analysis and modelling of environmental and climate data. This solution is integrated into interoperable data spaces, allowing public administrations, emergency management agencies and companies in the climate sector to access real-time information for decision-making.

This project is part of the call for sectoral data spaces from the Data Space Reference Centre [(CRED)](https://cred.digital.gob.es/inicio), under the Ministry for Digital Transformation and Public Administration, within the products and services programme.

### Platform
The platform will contribute to the **digitalization** of the climate resilience and emergency management sector, fostering the creation of **data-driven products** and **services** aligned with the principles of the **European Data Strategy** and the Recovery, Transformation and Resilience Plan.

### Beneficiary sectors
- Emergency management and civil protection
- Environment and climate change  
- Public administration and smart cities 
- Mobility and logistics

### Technologies

To ensure interoperability, trust, and security across the data space, the project integrates several core technologies. The main ones are:

- **APIs:** Public and private APIs are used to collect data from climate agencies, together with REST APIs designed specifically for the project.

- **Digital Twins:** Participants contribute hydrological and hydraulic models that are fed with data to provide predictions for the prevention of climate emergencies, such as the [TETIS Dashboard](https://tetis-dashboard-iiama.pgtec-vrain-dataspace.eu/) and [Hidris](https://hidris-vrain.pgtec-vrain-dataspace.eu/). Others contribute dashboards and interactive maps to explore real and future scenarios, such as IIAMA's [Water4Cast](https://water4cast-dashboard-iiama.pgtec-vrain-dataspace.eu/).

- **Smart Data Models:** Data schemas used to create a common ontology to standardise all data in the data space following the JSON-LD format. For more information go to the  [Smart Data Models section](../SmartDataModels/index.md).

- **Data Spaces:** Following the developments of Fiware for data spaces, the aim of the project is to implement a trusted, interoperable and federated data space that adds value to citizens and the government when making data-based decisions in the event of a climate emergency. Notable developments include the Trust Anchor, which registers the organisations admitted to the data space and is the root of trust for every credential, and a central Marketplace where providers publish governed offers.

- **Verifiable Credentials:** Access is based on verifiable credentials that follow European standards (OID4VC). Each participant issues credentials for its own users, which can be kept in a mobile wallet such as [Lissi Wallet](https://www.lissi.id/) or, for people with a digital certificate, in a custodial wallet. Services accept a credential only if its issuer is registered in the Trust Anchor and the provider's policies allow it. 

- **Cloud-native infrastructure:** Every component runs as a container on Kubernetes and is described as code with Terraform. The data space was designed for the cloud (AWS) and is currently operated on a k3s cluster at UPV, with public domains and Let's Encrypt certificates, which keeps it portable between environments. The project has the collaboration of the companies [Kanzo-Tech](https://kanzo.site/) and [Think-IT](https://think-it.io/) for the cloud migration. See [Deployment](../DataSpace/deployment.md).

### Data Sources

PGTEC combines real-time observations, with particular emphasis on the Comunitat Valenciana after the DANA, and forecasts from several weather prediction models.

**Observations.** Each provider takes part in the data space with its own connector.

| Provider | Data |
|---|---|
| [Agencia Estatal de Meteorología (AEMET)](https://www.aemet.es/es/portada) | Weather station observations and radar |
| [Associació Valenciana de Meteorologia (AVAMET)](https://www.avamet.org/mxo-meteoxarxaonline.html) | Observations of its station network, the densest in the region |
| [Confederación Hidrográfica del Júcar (CHJ)](https://www.chj.es/es-es/Paginas/Home.aspx) | SAIH Júcar: gauging stations, reservoirs and rain gauges |

**Forecasts.** They come from an [Open-Meteo](https://open-meteo.com/) server run inside the data space and from AEMET.

| Model | Produced by |
|---|---|
| AROME | [Météo-France](https://meteofrance.com/) |
| ICON-EU | [Deutscher Wetterdienst (DWD)](https://www.dwd.de/DE/Home/home_node.html) |
| IFS | [European Centre for Medium-Range Weather Forecasts (ECMWF)](https://www.ecmwf.int/) |
| GFS | [National Oceanic and Atmospheric Administration (NOAA)](https://www.noaa.gov/) |
| GEM | [Environment and Climate Change Canada](https://www.canada.ca/en/environment-climate-change.html) |
| UK Met Office models | [Met Office](https://www.metoffice.gov.uk/) |
| HARMONIE-AROME | [AEMET](https://www.aemet.es/es/portada) |

### Services offered

Currently, PGTEC offers the following data related services in the data space:

- **Hydrological Model [(TETIS)](https://iiama.webs.upv.es/en/technology-transfer/software/tetis/):** A spatially distributed hydrological and sediment cycle **simulation model** that divides the basin into regular cells and uses physically based parameters. As a comprehensive model, it can address **flooding** and erosion processes (with minute- or hour-level temporal resolution) as well as water-resources problems (daily resolution). It also includes a robust automatic **calibration algorithm** for both effective parameters and initial state variables, greatly simplifying practical implementation.

- **[TETIS Dashboard:](https://tetis-dashboard-iiama.pgtec-vrain-dataspace.eu/)** An interactive map to display the flood predictions of the TETIS model with the rainfall forecast by several weather models, alerts by colours, historical and user-defined storm simulations, and the real-time observations of the data space (AEMET, AVAMET, CHJ) on the same map.

- **[Water4Cast APP](https://water4cast-dashboard-iiama.pgtec-vrain-dataspace.eu/):** An application developed by IIAMA designed to provide a visualization and decision-support system to predict variables and indicators relevant to the efficient management of water resource systems and river basins. The case study focuses on the Cuenca del Júcar, the main basin in the Valencian Community.

- **[Hidris:](https://hidris-vrain.pgtec-vrain-dataspace.eu/)** A platform developed by VRAIN to simulate 2D floods (ANUGA) on a high-performance computing cluster, with a catalogue of terrain models and impact indicators. It can receive hydrographs from TETIS.

- **[Nowcast:](https://nowcast-vrain.pgtec-vrain-dataspace.eu/)** Very short-term rainfall prediction that combines AEMET radar and rain gauges, AVAMET gauges and numerical models.

- **[SmartFlow API:](https://smartflow-vrain.pgtec-vrain-dataspace.eu/auth)** Weather forecasts from several models in a single format, for applications and for machines.

See [Participants and services](../DataSpace/participants_and_services.md) for the full list, who provides each one and how to access them.

In the future, it is expected that the University of León will share the wildfire prediction model they have developed. Any additional participant joining the data space as a service provider will be incorporated accordingly.

<div style="text-align: center; width: 560px; margin: 0 auto;">
    
    <img 
        src="images/dana.png" 
        alt="Image of L'Horta Sud (Valencia) flooded after the DANA of October 29, 2024" 
        style="display: block; margin: 0 auto; max-width: 100%; height: auto;" 
        width="560" 
    />
    
    <h3 style="margin-top: 10px; font-size: 1.1em;">Image of L'Horta Sud (Valencia) Flooded After the DANA of October 29, 2024</h3>
    
</div>


!!! Tip "Next steps"

    Click on **Getting started** in the bottom navigation bar to advance to the next section.

    *You can use the buttons in the bottom navigation bar to navigate between the previous and next pages or jump to a section with the side navigation bars.*
