---
description: >-
  Review the Microsoft Azure Registry Scan permissions that Cortex Cloud
  requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Registry Scan permissions

Conditional (opt-in). This capability is deployed only when Registry Scanning is enabled. This capability adds container registry pull/read for image scanning. If the Private Registry sub-flow is enabled, the capability also includes a private-endpoint-approval permissions.

The following table lists the roles and policies that Cortex Cloud uses for Registry Scan:

| Role or policy                                                                                                                   | Description                                                                                                          | Created when                                                       |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [Registry Scanning Role (registryScanningRole-{suffix})](registry-scan/registry-scanning-role-registryscanningrole-suffix)       | Custom Azure RBAC role granting pull access to Azure Container Registry images and read access to registry metadata. | Registry Scanning capability enabled.                              |
| [Private Registry Role (azurePrivateRegistryRole-{suffix})](registry-scan/private-registry-role-azureprivateregistryrole-suffix) | Custom Azure RBAC role granting permission to approve private endpoint connections to Azure Container Registry.      | Both private registry connection and registry scanning are active. |
