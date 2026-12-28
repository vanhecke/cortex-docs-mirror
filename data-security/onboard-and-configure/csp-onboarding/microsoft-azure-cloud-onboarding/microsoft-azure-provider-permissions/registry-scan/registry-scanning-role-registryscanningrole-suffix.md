---
description: >-
  Review the Microsoft Azure permissions that Cortex Data Security requests for
  the Registry Scanning Role (registryScanningRole-{suffix}) in the Registry
  Scan capability.
tags:
  - cortex-data-security
---

# Registry Scanning Role (registryScanningRole-{suffix})

Custom Azure RBAC role granting pull access to Azure Container Registry images and read access to registry metadata. Read-only on registry data plane.

|                  |                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| Created when     | Registry Scanning capability enabled.                                                           |
| Assigned to      | Cortex Data Security Service Principal.                                                         |
| Assignment scope | Subscription.                                                                                   |
| Used by          | Cortex Data Security container-image scanner, on each scan cycle, to fetch images for analysis. |

**`registryScanningRole-{suffix}` permissions:**

| Permission                                       | Description                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft.ContainerRegistry/registries/pull/read | Read/pull from container registries. Cortex Data Security uses this for comprehensive asset discovery and security posture assessment across the Azure environment.                                                                                                                           |
| Microsoft.ContainerRegistry/registries/read      | Read the configuration and properties of Azure Container Registry (ACR) instances. Cortex Data Security uses this to assess container registry security settings such as export configurations as part of automation workflows. This read-only access does not modify any registry resources. |
