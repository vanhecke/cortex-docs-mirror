# ADS Outpost Role (ADSOutpostRole-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the ADS Outpost Role (ADSOutpostRole-{suffix}) in the Agentless Disk Scanning (ADS) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-outpost-role-adsoutpostrole-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-outpost-role-adsoutpostrole-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-outpost-role-adsoutpostrole-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-outpost-role-adsoutpostrole-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-outpost-role-adsoutpostrole-suffix

Custom Azure RBAC role granting read access to snapshots.

**Note:**
**Note**: With Terraform subscription onboarding, this role is created as `ADSOutpost-{suffix}`, without "Role" in the name. Terraform management group onboarding and both ARM onboarding paths create it as `ADSOutpostRole-{suffix}`.

Created when: ADS capability enabled.
Assigned to: Cortex Service Principal.
Assignment scope: Matches the onboarded scope.
Used by: ADS, to read snapshot metadata during a scan run.

**`ADSOutpostRole-{suffix}` permissions:**

[only XSIAM]

| Permission | Description |
|---|---|
| Microsoft.Compute/snapshots/read | Read snapshot metadata across the tenant to manage ADS scan snapshot lifecycle. |

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

| Permission | Description |
|---|---|
| Microsoft.Compute/snapshots/read | Read snapshot metadata to manage ADS scan snapshot lifecycle. |

[/only]
