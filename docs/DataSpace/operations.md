---
title: Operations and Troubleshooting
---

## Introduction

This page collects the most common problems when using the data space and what to check. Each entry follows *symptom → what to check*.

## Quick checks

These public endpoints tell whether a participant is correctly published and registered:

```bash
curl -s https://<participant>.pgtec-vrain-dataspace.eu/.well-known/did.json | head -c 200
curl -s https://tir.citcom-vrain-dataspace.eu/v4/issuers | head -c 200
```

## Access and credentials

### A service rejects a user although the credential is valid

1. **Does the credential carry the role?** A `ServiceCredential` or `MachineCredential` needs the role granted by the offer (for example `tetis_user`).
2. **Was the credential issued after the role was assigned?** Roles only appear in credentials issued afterwards: request a new one.
3. **Has the purchase finished?** The order must be `completed` in the Marketplace.
4. **Still rejected?** Wait a couple of minutes and then ask the provider of the service to review the access of your organisation.

## Purchases in the Marketplace

When a purchase does not grant access, check:

1. **Order status.** Access is granted only when the order is `completed`. Any other status is treated as a stop (revocation), so do not set a completed order back to `inProgress` to retry it.
2. **Organisation profile of the provider.** It must include the contract-management data described in [Publishing offers](marketplace.md). Without them, the access is not created.
3. **Product Specification.** The credentials configuration and the ODRL policy must be saved as they are, without wrapping them inside another structure.
4. **E-mail notifications.** An organisation without a contact e-mail in its profile does not receive them.

## Login with a digital certificate

If the browser does not ask for a certificate, check that it is installed in the browser and reload the page. See [Custodial wallet](custodial_wallet.md).

## Related pages

- [Access control](access_control.md), [Marketplace](marketplace.md) and [Network and certificates](network_and_certificates.md).
