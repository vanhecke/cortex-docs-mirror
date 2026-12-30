---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the Microsoft Graph application permission role in the Graph Application
  Integration module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Microsoft Graph application permission

The following Azure permissions are granted by the **Microsoft Graph application permission** role.

| Permission                             | Assigned To (Component)                | Applies To (Scope) | Principal (Identity)                   | Description                                                                                                                                                                                        |
| -------------------------------------- | -------------------------------------- | ------------------ | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft Graph `Application.Read.All` | Monitored Azure Tenant (Admin Consent) | Azure tenant       | Outpost app registration (application) | Microsoft Graph application permission enabling the "Microsoft Graph Application" integration for asset discovery and risk management. Requested at onboarding and activated during Admin Consent. |
