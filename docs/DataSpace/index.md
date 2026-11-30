---
icon: material/hub
title: Data Space
---
## PGTEC Data Space

The PGTEC data space is a climate and hydrometeorological data space designed to share information between organisations in a governed and interoperable way. It is not just a file repository, but an infrastructure where data, models and services can be exchanged under clear rules for access and quality.

This section explains the role of the data space inside the project and serves as an entry point to the rest of the technical documentation.

### What is the PGTEC data space?

The PGTEC data space connects organisations that:

- Produce climate, hydrological and meteorological data
- Exploit that data for prediction, risk analysis and early warning services
- Need guarantees about governance, traceability and responsible use of information

Some key principles of the data space are:

- <strong>Semantic interoperability</strong>   
  Data is represented using common information models, based on Smart Data Models, so that different systems can understand each other.

- <strong>Technical interoperability</strong>   
  Data exchange happens through standardised APIs and components, using FIWARE and NGSI technologies.

- <strong>Governance and trust</strong>   
  Participants are identified using cryptographic identifiers and, progressively, verifiable credentials that describe their roles and permissions.

- <strong>Service orientation</strong>   
  Besides raw datasets, the data space exposes processing flows, models and services that can be directly integrated into external applications.

### Main building blocks

The PGTEC data space is built on several functional blocks, each described in its own section:

- <strong>Data Sources and Services</strong>   
  Description of climate and hydrological data providers, their variables, frequency, coverage and usage conditions.  
  See [Data Sources](../data_sources/index.md) and [Data and services](../getting_started/data_and_services.md).

- <strong>Common information models</strong>   
  Shared data models for forecast series, observations and streamflow, based on Smart Data Models.  
  See [Smart Data Models](../SmartDataModels/index.md).

- <strong>Data Flow and processing</strong>   
  Ingestion, normalisation, historical storage and publication of data, implemented with scheduled jobs and FIWARE components.  
  See [Data Flow](../pipeline/index.md).

- <strong>Identity, trust and access</strong>   
  The identity layer of the data space, where participants, their identifiers and the credentials that control access are managed. Access is decided by credentials, trusted lists and ODRL policies.  
  See [Identities and verifiable credentials](identities_and_credentials.md), [Access control](access_control.md) and the [Custodial wallet](custodial_wallet.md).

- <strong>Marketplace and onboarding</strong>   
  The central catalogue where providers publish offers and consumers acquire access, and the portal where organisations request membership.  
  See [Marketplace](marketplace.md) and [Onboarding](../getting_started/onboarding.md).

- <strong>Participants and services</strong>   
  Who is in the data space today and which services each participant publishes.  
  See [Participants and services](participants_and_services.md).

- <strong>Infrastructure and operations</strong>   
  How the data space is deployed (Terraform on k3s), how networking and certificates work, the administration dashboard and troubleshooting.  
  See [Deployment](deployment.md), [Network and certificates](network_and_certificates.md), [FDSC Dashboard](dashboard.md) and [Operations](operations.md).

### How to use this section?

The pages are grouped by audience:

- **I want to understand the data space**: read this introduction, the [architecture](arquitecture.md) and [Participants and services](participants_and_services.md).
- **I want to use a service**: see [Getting credentials](keycloak.md), then [Data transaction](verifiable_credentials.md) for a command-line walk-through, or log in to a dashboard with a wallet or a digital certificate ([Custodial wallet](custodial_wallet.md)).
- **I want to publish a service or data**: go to [Publishing offers](marketplace.md) and [Access control](access_control.md).
- **I want to join as a participant**: follow [Join data space](../getting_started/join_data_space.md) and [Onboarding](../getting_started/onboarding.md).
- **I am a citizen**: see [how to join as a citizen](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania); no connector is needed.
- **I administer the data space**: see [Participant onboarding](admin_portal_onboarding.md), [Deployment](deployment.md), [FDSC Dashboard](dashboard.md) and [Operations](operations.md).
