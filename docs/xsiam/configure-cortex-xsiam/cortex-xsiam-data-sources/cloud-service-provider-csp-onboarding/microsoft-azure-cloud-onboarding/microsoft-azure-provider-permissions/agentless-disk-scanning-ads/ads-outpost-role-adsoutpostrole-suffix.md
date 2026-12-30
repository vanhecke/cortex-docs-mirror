# ADS Outpost Role (ADSOutpostRole-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Agentless Disk Scanning (ADS) permissions > ADS Outpost Role (ADSOutpostRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-outpost-role-adsoutpostrole-suffix
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the ADS Outpost Role (ADSOutpostRole-{suffix}) in the Agentless Disk Scanning (ADS) capability.
Custom Azure RBAC role granting read access to snapshots.

> **Note:** **Note**: With Terraform subscription onboarding, this role is created as `ADSOutpost-{suffix}`, without "Role" in the name. Terraform management group onboarding and both ARM onboarding paths create it as `ADSOutpostRole-{suffix}`.

|  |  |
| --- | --- |
| Created when | ADS capability enabled. |
| Assigned to | Cortex XSIAM Service Principal. |
| Assignment scope | Matches the onboarded scope. |
| Used by | ADS, to read snapshot metadata during a scan run. |

**`ADSOutpostRole-{suffix}` permissions:**

| Permission | Description |
| --- | --- |
| Microsoft.Compute/snapshots/read | Read snapshot metadata across the tenant to manage ADS scan snapshot lifecycle. |
