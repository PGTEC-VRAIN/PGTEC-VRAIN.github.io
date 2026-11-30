---
hide:
  - toc
title: Marketplace
---

## Introduction

The PGTEC Data Space includes a central marketplace where data providers can publish their data and services as governed offers. Publishing an offer makes a resource discoverable by consumers and enforces the access policies defined by the provider, including credential requirements and ODRL usage policies.

This section describes the full process for publishing a data offer in the marketplace. The example below uses **VRAIN** as the data provider participant, with the interface in English.

The marketplace is available at [marketplace.pgtec-vrain-dataspace.eu](https://marketplace.pgtec-vrain-dataspace.eu). Its interface is available in **Spanish and English**, and it includes a **Guides** section (`/guides`) with step-by-step help for providers and consumers.

The publication process consists of three main stages after logging in:

1. Creating a **Product Specification** defines what is being offered and its access policies.
2. Creating a **Catalogue** groups one or more offers under a named collection. In PGTEC each provider has its own catalogue, which is how consumers filter offers by provider.
3. Creating a **Product Offer** ties the specification and catalogue together into a published, consumable offer.

!!! tip "Before you start"

    - Your organisation must be a member of the data space ([Onboarding](../getting_started/onboarding.md)) and its connector must be running.
    - You need the organisation profile of the marketplace to include the **contract-management** data of your connector. Without it, purchases cannot be notified to you. The values are the *Client ID* `contract-management`, the *Scopes* `external-marketplace` and the address `https://contract-management-<participant>.pgtec-vrain-dataspace.eu`. The Guides section of the marketplace shows them.
    - Add a **name** and **description** to the organisation profile (a plain name rather than the DID) and a contact **e-mail**: the name is shown to consumers and the e-mail receives order notifications.

## Publishing a Data Offer

### 1º: Login to the Marketplace

Access the central marketplace and log in with a verifiable credential. There are two ways:

- **Wallet**: present the credential stored in the provider's wallet. The login relies on the OID4VC protocol, so the user must present the credential issued by their Keycloak instance (see [Keycloak & Lissi Wallet](keycloak.md)).
- **Digital certificate**: choose the certificate option and select your FNMT/DNIe/ACCV certificate. The [custodial wallet](custodial_wallet.md) presents the credential on your behalf.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_login.png" alt="Marketplace sign-in: digital certificate or wallet" width="460" height="auto">
</div>

Once logged in, open the user menu and select **My Offerings**:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_user_menu.png" alt="User menu of the marketplace with the My Offerings entry" width="390" height="auto">
</div>

The left-hand menu of *My offerings* gives access to the catalogues, the product offers and the specifications. Each list has one tab per status.

### 2º: Create a Product Specification

A Product Specification describes the resource being offered - its metadata, features, and access policies.

In *My offerings*, select **Products** (under *Specifications*) and click **Add new product specification**:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_product_specs.png" alt="List of product specifications" width="100%" height="auto">
</div>

The form has eight steps. Move on with **Save and continue**.

**General info**: the name of the specification and a product image (both required), plus optional attachments.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_spec_general.png" alt="Product specification: general information" width="100%" height="auto">
</div>

**Product details**: the product description and how it works (both required). In the description, explain what you offer and add the link to the service.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_spec_details.png" alt="Product specification: product details" width="100%" height="auto">
</div>

**Dataspace configuration**: here you define the access to the product, with two entries.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_spec_dataspace.png" alt="Product specification: dataspace configuration with the two policies" width="100%" height="auto">
</div>

Click **Add dataspace configuration** for each one, give it a name, choose its type, paste the JSON value and save it:

- **Credentials configuration**: links the specification to the provider's Credential Config Service, defining the credential type and role required to access the service.
- **Authorization policy**: attaches an ODRL policy that restricts who can access the data or service.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_spec_dataspace_dialog.png" alt="Dialog to add a dataspace configuration option" width="560" height="auto">
</div>

The JSON of both entries is shown to consumers in plain language, with the original JSON available behind an information icon. The Guides section contains policy templates (service access by role, by organisation...). See [Writing policies](#writing-policies) below.

The rest of the steps (configuration options, service and resource specifications, FAQs and compliance profile) complete the description of the product. Finish the form to create it.

!!! warning "Validate the Product Specification"

    A new specification stays in the **Draft** tab. Open its actions menu (⋮) and select **Validate**; it moves to the **Validated** tab and can then be used in a Product Offer.

### 3º: Create a Catalogue

A Catalogue groups one or more product offers under a named collection visible in the marketplace.

In *My offerings*, select **Catalogues** and click **Add new catalogue**:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_catalogues.png" alt="List of catalogues" width="100%" height="auto">
</div>

Fill in the name and description and click **Next step**:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_catalogue_new.png" alt="Creating a new catalogue" width="100%" height="auto">
</div>

Review the summary and click **Create catalogue**:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_catalogue_summary.png" alt="Summary of the new catalogue" width="100%" height="auto">
</div>

!!! warning "Publish the Catalogue"

    The catalogue is created as a **Draft**. Publish it from its actions menu (⋮) with **Publish**, so that it is visible in the marketplace and its offers can be found.

### 4º: Create a Product Offer

The Product Offer is the published entry in the marketplace. It links the Product Specification and Catalogue together and defines the terms under which consumers can request access.

In *My offerings*, select **Product offers** and click **New product offer**:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_offers.png" alt="List of product offers" width="100%" height="auto">
</div>

**Step 1, General info**: the name of the offer, the Product Specification created before, the catalogue and a short overview.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_offer_general.png" alt="Product offer: general information" width="100%" height="auto">
</div>

**Step 2, Category**: the category of the offer and, optionally, some tags.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_offer_category.png" alt="Product offer: category" width="100%" height="auto">
</div>

**Step 3, Terms & Conditions**: the conditions of use that a consumer must accept before requesting the offer. You can write them or upload a document.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_offer_terms.png" alt="Product offer: terms and conditions" width="100%" height="auto">
</div>

**Step 4, Price plans**: choose **Free**, tailored pricing or an online paid price.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_offer_price.png" alt="Product offer: price plans" width="100%" height="auto">
</div>

**Step 5, Procurement mode**: choose how consumers get the offer and click **Create offer**.

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt_offer_procurement.png" alt="Product offer: procurement mode" width="100%" height="auto">
</div>

!!! warning "Publish the Product Offer"

    The offer is created as a **Draft** and consumers cannot see it yet. Publish it from its actions menu (⋮) with **Publish**. Only then does it appear in the marketplace.

## Example: PGTEC Marketplace

As an example, the following screenshot shows several climate data and service offers published by different participants of the PGTEC Data Space:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/mkt.png" alt="PGTEC Marketplace: the offers published by the participants" width="100%" height="auto">
</div>

## Writing policies

Two JSON documents define access to an offer:

- **Credentials configuration**: which credential type and which issuer-side role are required.
- **Authorization policy (ODRL)**: which path and method may be used and by whom.

This is the policy that opens the Water4Cast service of IIAMA to holders of a `ServiceCredential` with the role `clearence1` issued by IIAMA itself:

```json
{
  "@id": "https://iiama.pgtec-vrain-dataspace.eu/policy/iiama/water4cast-access",
  "odrl:uid": "https://iiama.pgtec-vrain-dataspace.eu/policy/iiama/water4cast-access",
  "@type": "odrl:Policy",
  "odrl:permission": {
    "odrl:assigner": "did:web:iiama.pgtec-vrain-dataspace.eu",
    "odrl:action": "odrl:use",
    "odrl:target": {
      "@type": "odrl:AssetCollection",
      "odrl:source": "urn:asset",
      "odrl:refinement": {
        "@type": "odrl:Constraint",
        "odrl:leftOperand": "http:path",
        "odrl:operator": "http:isInPath",
        "odrl:rightOperand": {
          "@value": "/water4cast",
          "@type": "xsd:string"
        }
      }
    },
    "odrl:assignee": {
      "@type": "odrl:PartyCollection",
      "odrl:source": "urn:user",
      "odrl:refinement": {
        "@type": "odrl:LogicalConstraint",
        "odrl:and": [
          {
            "@type": "odrl:Constraint",
            "odrl:leftOperand": "vc:currentParty",
            "odrl:operator": "odrl:eq",
            "odrl:rightOperand": {
              "@value": "did:web:iiama.pgtec-vrain-dataspace.eu",
              "@type": "xsd:string"
            }
          },
          {
            "@type": "odrl:LogicalConstraint",
            "odrl:and": [
              {
                "@type": "odrl:Constraint",
                "odrl:leftOperand": "vc:role",
                "odrl:operator": "odrl:hasPart",
                "odrl:rightOperand": {
                  "@value": "clearence1",
                  "@type": "xsd:string"
                }
              },
              {
                "@type": "odrl:Constraint",
                "odrl:leftOperand": "vc:type",
                "odrl:operator": "odrl:hasPart",
                "odrl:rightOperand": {
                  "@value": "ServiceCredential",
                  "@type": "xsd:string"
                }
              }
            ]
          }
        ]
      }
    }
  },
  "@context": {
    "odrl": {
      "@id": "http://www.w3.org/ns/odrl/2/",
      "@prefix": true
    },
    "dome-op": {
      "@id": "https://github.com/DOME-Marketplace/dome-odrl-profile#",
      "@prefix": true
    },
    "xsd": {
      "@id": "http://www.w3.org/2001/XMLSchema#",
      "@prefix": true
    },
    "json": {
      "@id": "https://odrl-pap.io/json#",
      "@prefix": true
    },
    "dspace": {
      "@id": "https://w3id.org/dspace/2024/1/",
      "@prefix": true
    },
    "vc": {
      "@id": "https://www.w3.org/2018/credentials#",
      "@prefix": true
    },
    "http": {
      "@id": "https://github.com/SEAMWARE/odrl-pap/http#",
      "@prefix": true
    }
  }
}
```

How to read it:

- `odrl:target` is the resource: any request whose path is inside `/water4cast` (`http:isInPath`).
- `odrl:assignee` is who may use it: a credential whose current party is `did:web:iiama…` (`vc:currentParty`), **and** which carries the role (`vc:role`) and is of type `ServiceCredential` (`vc:type`).
- Policies created by a purchase have the same shape, with the buyer's DID as `vc:currentParty` and the order identifier appended to `odrl:uid`, which lets access be revoked when the order is cancelled.

Points to keep in mind:

- Every policy needs an `odrl:uid`.
- A target of type `AssetCollection` needs a refinement (here, the path).
- A list of constraints with a **single** element is rejected by the policy store (`Only @list is supported`): write an explicit `odrl:and` with at least two constraints, or use a single constraint without the list.
- Declare the `xsd` prefix in the `@context`.
- The policy applies only to the provider's own connector. How the three layers (issuer, local list and policy) combine is explained in [Access control](access_control.md).

## Acquiring an offer (consumers)

The marketplace has a step-by-step [guide to consume data and services](https://marketplace.pgtec-vrain-dataspace.eu/guides?g=consume). In short:

1. Log in to the marketplace with your organisation's credential.
2. Search the catalogue (you can filter by provider, category and sort the results) and open an offer: the page shows the description, the terms and the access policies in plain language.
3. Accept the terms and request the offer.
4. The provider is notified and its connector registers your organisation's access (a trusted-list entry and a policy restricted to your organisation). When this finishes, the order moves to `completed`.
5. The people of your organisation who hold a credential with the offer's role can now use the service. They do not need to buy it again.

Your order and its status appear in your profile. Cancelling or terminating an order revokes the access.

## Notifications

When e-mail notifications are enabled in the marketplace, the platform sends messages for:

- **Providers**: a new order for one of their offers.
- **Buyers**: confirmation of the order and each change of status.
- **Administrators**: a monthly summary of activity.

Messages go to the contact **e-mail** in the organisation profile; an organisation without e-mail does not get notifications. The platform detects orders and status changes by polling the TM Forum API, so changes made directly by contract management are also notified.

## Troubleshooting a purchase

If the provider does not receive the order or access is not granted, follow the checklist in [Operations](operations.md#purchases-in-the-marketplace).
