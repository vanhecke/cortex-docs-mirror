# ADS Outpost Role (ADSOutpostRole-{suffix})

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Agentless Disk Scanning (ADS) permissions > ADS Outpost Role (ADSOutpostRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-outpost-role-adsoutpostrole-suffix
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Microsoft Azure permissions that Cortex Cloud requests for the ADS Outpost Role (ADSOutpostRole-{suffix}) in the Agentless Disk Scanning (ADS) capability.
Custom Azure RBAC role granting read access to snapshots.

> **Note:** **Note**: With Terraform subscription onboarding, this role is created as `ADSOutpost-{suffix}`, without "Role" in the name. Terraform management group onboarding and both ARM onboarding paths create it as `ADSOutpostRole-{suffix}`.

|  |  |
| --- | --- |
| Created when | ADS capability enabled. |
| Assigned to | Cortex Cloud Service Principal. |
| Assignment scope | Matches the onboarded scope. |
| Used by | Cortex Cloud ADS, to read snapshot metadata during a scan run. |

**`ADSOutpostRole-{suffix}` permissions:**

| Permission | Description |
| --- | --- |
| Microsoft.Compute/snapshots/read | Read snapshot metadata to manage ADS scan snapshot lifecycle. |
