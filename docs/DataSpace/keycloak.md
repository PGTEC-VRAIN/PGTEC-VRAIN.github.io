---
title: Keycloak & Lissi Wallet
---

## Introduction

This section describes the process for obtaining verifiable credentials within the PGTEC Data Space. This process involves two main components:

- **Keycloak**: User management service where verifiable credentials are generated through the [OID4VC](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) (OpenID for Verifiable Credential Issuance) plugin.
- **Lissi Wallet**: The [Lissi Wallet](https://www.lissi.id/) app that stores and manages the verifiable credentials on the user's device.

!!! tip "Are you a citizen?"

    You do not need access to any participant's Keycloak. Request your credential following [how to join as a citizen](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania).

## Components

- **Keycloak**: An open-source Identity and Access Management solution that, combined with the OID4VC protocol extension, acts as a credential issuer for the data space. Each participant in the data space has a dedicated Keycloak instance deployed for its own users.

- **Lissi Wallet**: A mobile application for iOS and Android that allows users to receive, store, and present verifiable credentials in a secure and standardised way.

## Credential Issuance Process

The following steps describe how a data space participant can obtain a verifiable credential through Keycloak and store it in a wallet. The example below uses **VRAIN** as the data space participant and the [Lissi Wallet](https://www.lissi.id/) on the phone (personal data in the screenshots is blurred).

### 1º: Access the Keycloak instance and select the realm

The first step is to access the Keycloak instance deployed for the participant. In the case of VRAIN, the instance is available at [https://keycloak-vrain.pgtec-vrain-dataspace.eu/](https://keycloak-vrain.pgtec-vrain-dataspace.eu/). Log in with the administrator account, open **Manage realms** in the left-hand menu and select the **provider** realm:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/keycloak_realm.png" alt="Keycloak Manage realms page with the provider realm" width="700" height="auto">
</div>

### 2º: Access the user and impersonate

The manager of the organisation's Keycloak creates each user with a username and password, and gives these credentials to the user.

Once inside the provider realm, navigate to the **Users** section in the left-hand menu and select the user for whom the credential needs to be issued:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/keycloak_users.png" alt="Keycloak Users list" width="700" height="auto">
</div>

To act on behalf of that user, open the **Action** menu in the upper right corner of the user details, click **Impersonate** and confirm. The account console of that user opens in a new tab:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/keycloak_impersonate.png" alt="Keycloak Impersonate user confirmation" width="700" height="auto">
</div>

### 3º: Issue the credential and scan it with the wallet

In the account console, navigate to the **Verifiable Credentials** section. It lists the credentials available to the user. Click **Issue to Wallet** next to the one you need:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/keycloak_credential_list.png" alt="Verifiable Credentials list in the Keycloak account console" width="700" height="auto">
</div>

Keycloak asks you to re-authenticate with the user's password, the one provided by the manager of the organisation's Keycloak. It then shows a QR code that must be scanned with the wallet. If the wallet is on the same device, open the **Offer URL** link instead (the QR code in the image is blurred on purpose):

<div style="text-align: center;">
<img src="../../assets/images/dataspace/keycloak_credential.png" alt="Keycloak credential offer with its QR code" width="450" height="auto">
</div>

To add the credential, open the Lissi Wallet and tap the **QR code** button in the lower right corner:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/wallet_lissi_home.jpeg" alt="Lissi wallet home screen with the QR code button" width="300" height="auto">
</div>

Scan the QR code displayed in Keycloak and confirm the credential offer. The verifiable credential is then stored in the wallet. Back in Keycloak, click **Continue**.

Tap the credential in the wallet to check its details: type, issuer, validity dates, user data and roles. The example below is a `LegalPersonCredential` issued by the Keycloak of **AVAMET**:

<div style="text-align: center;">
<img src="../../assets/images/dataspace/wallet_lissi_credential.jpeg" alt="Credential details in the Lissi wallet: type, issuer and validity" width="300" height="auto">
<img src="../../assets/images/dataspace/wallet_lissi_roles.jpeg" alt="Credential details in the Lissi wallet: user data and roles" width="300" height="auto">
</div>

!!! note "FIWARE connector 10.x"

    The screenshots in this section correspond to the **10.x** connector that the data space runs. This version improves the wallet layer, with support for wallets such as the [Lissi Wallet](https://www.lissi.id/), a better experience on iOS and Android and wider standards compliance.

!!! tip "No mobile wallet?"

    People with a digital certificate (FNMT, DNIe, ACCV) do not need to carry a credential in a phone: the [custodial wallet](custodial_wallet.md) issues and presents it for them when they log in.

## Which credential should I request?

| I want to... | Credential |
|---|---|
| Log in to the Marketplace as an organisation | `LegalPersonCredential` |
| Use a dashboard or an application of a provider | `ServiceCredential` with the role of the offer (for example `tetis_user`) |
| Call an API from a program | `MachineCredential` |

The roles a credential carries depend on what the organisation has acquired in the Marketplace and on the roles assigned to the user in the realm. See [Access control](access_control.md).
