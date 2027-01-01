---
description: >-
  Review the Microsoft Graph permission that Cortex Cloud uses to discover
  applications in your Azure tenant.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Microsoft Graph application permission (Application.Read.All)

Microsoft Graph application permission that lets Cortex Cloud read the application registrations in the Azure tenant that you monitor. The template only requests the permission. It takes effect after an administrator of the tenant grants consent.

|                  |                                                                |
| ---------------- | -------------------------------------------------------------- |
| Created          | For every outpost, unless you bring your own app registration. |
| Assigned to      | The outpost app registration.                                  |
| Assignment scope | The Azure tenant that you monitor, after admin consent.        |
| Used by          | Cortex Cloud, for the Microsoft Graph Application integration. |

**Microsoft Graph application permissions:**

| Permission                             | Purpose                                                                                                                                                                                            |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft Graph `Application.Read.All` | Microsoft Graph application permission enabling the "Microsoft Graph Application" integration for asset discovery and risk management. Requested at onboarding and activated during Admin Consent. |
