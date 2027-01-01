---
description: >-
  Review the Microsoft Graph permission that Cortex Data Security uses to
  discover applications in your Azure tenant.
tags:
  - cortex-data-security
---

# Microsoft Graph application permission (Application.Read.All)

Microsoft Graph application permission that lets Cortex Data Security read the application registrations in the Azure tenant that you monitor. The template only requests the permission. It takes effect after an administrator of the tenant grants consent.

|                  |                                                                        |
| ---------------- | ---------------------------------------------------------------------- |
| Created          | For every outpost, unless you bring your own app registration.         |
| Assigned to      | The outpost app registration.                                          |
| Assignment scope | The Azure tenant that you monitor, after admin consent.                |
| Used by          | Cortex Data Security, for the Microsoft Graph Application integration. |

**Microsoft Graph application permissions:**

| Permission                             | Purpose                                                                                                                                                                                            |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft Graph `Application.Read.All` | Microsoft Graph application permission enabling the "Microsoft Graph Application" integration for asset discovery and risk management. Requested at onboarding and activated during Admin Consent. |
