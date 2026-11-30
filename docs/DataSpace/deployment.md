---
title: Deployment and Infrastructure
---

## Introduction

The whole data space is described as code with **Terraform** and runs on a **k3s** Kubernetes cluster on a server at UPV. This page gives an overview of how the deployment is organised. It is aimed at organisations that want to understand what joining with their own connector involves.

## Deployment layers

The deployment is built in layers, each one depending on the previous ones:

| Order | Layer | Content |
|---|---|---|
| 1 | Certificates | Automatic HTTPS certificates for the public services |
| 2 | Trust Anchor | Registry of the participants admitted to the data space |
| 3 | Central Marketplace | Catalogue of offers and management of purchases |
| 4 | Onboarding and custodial wallet | Membership requests and login with a digital certificate |
| 5 | Participant connectors | One FIWARE Data Space Connector per participant, plus the real-time layer for data providers |
| 6 | Provider services | Dashboards, models and APIs published behind each connector |

## One shared module for every connector

All connectors are deployed from the **same Terraform module**, configured with a few variables per participant (name, domain and optional features). Adding a participant therefore means providing those values, not duplicating infrastructure code, and improvements to the module (for example the [admin dashboard](dashboard.md)) reach every participant on its next update.

A participant has up to three parts:

1. **Its own namespace**, which isolates it from the other participants.
2. **The connector**: credential issuer, verifier, gateway, policies and trusted lists ([Architecture](arquitecture.md)).
3. **A real-time layer**, only for data providers such as AEMET, AVAMET and CHJ: Airflow, Orion-LD, Mintaka and TimescaleDB.

## After deploying a connector

- The participant's DID is registered in the Trust Anchor through the [onboarding process](../getting_started/onboarding.md).
- Users and roles are configured in the participant's Keycloak ([Getting credentials](keycloak.md)).
- Offers are published in the [Marketplace](marketplace.md).

Organisations interested in deploying a connector should contact the data space operator.

## Related pages

- [Architecture](arquitecture.md) and [Participants and services](participants_and_services.md).
- [Operations](operations.md).
