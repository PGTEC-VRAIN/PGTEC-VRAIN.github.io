# Join Data Space
## Join the PGTEC Data Space

This page explains how organisations can participate in the PGTEC data space.

The approach is aligned with other European Data Space initiatives, where access is based on trusted digital identities and the deployment of interoperable data space connectors.

## Participation roles

There are several ways to interact with PGTEC:

- <strong>Data Consumer</strong>    
  An organisation that wants to reuse PGTEC data (for example in dashboards, decision-support tools or research workflows).

- <strong>Data Provider</strong>    
  An organisation that wants to publish its own climate, hydrological or risk-related data into PGTEC using the agreed Smart Data Models.

- <strong>Service Provider</strong>  
  A partner that builds applications on top of PGTEC, such as early warning services, modelling platforms or analytics tools.

The technical and governance requirements will depend on the chosen role.

## What will you need?

To participate in the data space with your own connector, you need two main elements (in citizen mode you need neither, see [below](#joining-as-a-citizen)):

1. <strong>An organisational digital identity</strong>    
   This is often realised as a verifiable credential or digital certificate that uniquely identifies your organisation and its roles inside the data space. Components like VC issuers and Trust Anchors are used to manage these credentials.

2. <strong>A Data Space connector</strong>    
   A software component deployed in your own infrastructure that handles authentication, authorisation and data exchange with the rest of the ecosystem. In FIWARE-based Data Spaces, reference implementations of connectors are available as open source.

PGTEC follows this pattern: organisations connect using standard, reusable components (the FIWARE Data Space Connector, deployed from a shared Terraform module) instead of custom one-off integrations. The organisation identity is a DID registered in the Trust Anchor (any method is accepted, `did:web` is recommended), and credentials are issued by the participant's own Keycloak ([Identities and credentials](../DataSpace/identities_and_credentials.md)).

## Join

There are different ways to participate in the data space. These are the detailed processes.

### Joining as a citizen

If you want to use the services as a person, also as a member of a consumer organisation, you do **not** need to deploy a connector or have a DID. The citizen issuer (`keycloak-ciudadania`) issues your verifiable credential:

1. In the [Onboarding portal](https://onboarding.pgtec-vrain-dataspace.eu/submit) choose *Citizen* and give your name and e-mail address.
2. You receive an e-mail with your user, a temporary password and a link to get your credential.
3. Install the Lissi Wallet on your phone and save the credential in it.
4. Open a service (for example TETIS) and log in with your wallet.

The full guide is in [how to join as a citizen](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania). Each provider decides what citizens can do in its services, and citizens do not buy offers in the Marketplace.

### Joining as a Data Consumer

A consumer organisation can choose between two options:

- **Citizen mode**, without deploying anything: its people join [as citizens](#joining-as-a-citizen) and use the services that providers open to citizens. Offers cannot be bought in the Marketplace in this mode.
- **Own connector**: the organisation joins the data space with its DID, issues its own credentials and acquires offers in the Marketplace.

With its own connector, the steps are:

1. <strong>Request membership</strong>    
   Use the [Onboarding portal](onboarding.md): fill in your organisation data and DID, and upload the signed membership agreement. You can track the request with the identifier you receive.

2. <strong>Obtain credentials</strong>    
   Once the administrators approve the request, your DID is registered in the Trust Anchor. Your users then obtain their credentials from your organisation's issuer ([Getting credentials](../DataSpace/keycloak.md)). The login with a digital certificate is available through the [custodial wallet](../DataSpace/custodial_wallet.md).

3. <strong>Find and acquire offers</strong>    
   Browse the [Marketplace](https://marketplace.pgtec-vrain-dataspace.eu) and request the offers you need, following the [guide to consume data and services](https://marketplace.pgtec-vrain-dataspace.eu/guides?g=consume). Add a contact e-mail to your organisation profile to receive notifications. When the order is completed, your organisation has access with the role of the offer.

4. <strong>Use the data and services</strong>    
   Call the APIs with your credentials, as shown in [Data transaction](../DataSpace/verifiable_credentials.md), or open the dashboards. The data follow the Smart Data Models described in the documentation.

### Joining as a Data Provider

If you want to contribute data to PGTEC, the process extends the consumer steps with additional tasks:

1. <strong>Align with Smart Data Models</strong>   
   Map your internal data structures to the Smart Data Models used in PGTEC so that your information can be interpreted consistently.

2. <strong>Implement ingestion logic</strong>   
   Reuse or adapt the ingestion scripts of a real-time layer, or equivalent ones, to pull or receive your data and transform it into PGTEC entities.

3. <strong>Deploy your connector</strong>  
   The connector of a participant is deployed with the shared module (a participant folder with a few variables), in its own namespace, together with a real-time layer if you publish data ([Deployment](../DataSpace/deployment.md)). It includes your Keycloak as credential issuer and your gateway.

4. <strong>Publish your offers</strong>  
   Create the product specification with its credential configuration and ODRL policy, a catalogue and the offer ([Publishing offers](../DataSpace/marketplace.md)). Define under which conditions your data can be accessed, including licensing, retention and usage constraints.

5. <strong>Administer it</strong>  
   Use the [FDSC Dashboard](../DataSpace/dashboard.md) to review your policies and trusted issuers and see who is using your services.

## Current status

PGTEC is **in production**: the data space, the Marketplace and the onboarding process are available, and several participants are connected ([Participants and services](../DataSpace/participants_and_services.md)). Bear in mind that:

- Membership requests are reviewed manually by the data space administrators.
- Some provider-side configuration (for example granting a new issuer access to a service) is still done by the operator.
- Endpoints, policies and governance details can change as the data space evolves, and this documentation is updated with them.

While your request is being reviewed, you can:

- Explore the [Marketplace](https://marketplace.pgtec-vrain-dataspace.eu) and the [Participants and services](../DataSpace/participants_and_services.md) page.
- Review the [Data Sources](../data_sources/index.md) and [Smart Data Models](../SmartDataModels/index.md) sections to prepare your systems.

For questions, contact the PGTEC coordinators through the contact information of the main project website.
