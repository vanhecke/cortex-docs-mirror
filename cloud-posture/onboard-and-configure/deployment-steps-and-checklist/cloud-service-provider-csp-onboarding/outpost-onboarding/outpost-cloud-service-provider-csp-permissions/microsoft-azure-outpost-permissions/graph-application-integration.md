---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud uses for the
  Microsoft Graph Application integration, organized by role.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Graph Application Integration permissions

Graph Application Integration permissions let Cortex Cloud discover the applications that are registered in your Azure tenant and assess their risk.

The following table lists the roles that the Microsoft Graph Application integration uses:

| Role or policy                                                                                                                        | Description                                                                                                                                            | Created                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- |
| [Microsoft Graph application permission (Application.Read.All)](graph-application-integration/microsoft-graph-application-permission) | Lets Cortex Cloud read the application registrations in your tenant. Read-only. Takes effect only after an administrator of the tenant grants consent. | For every outpost, unless you bring your own app registration |
