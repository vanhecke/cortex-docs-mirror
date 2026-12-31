# ADS Scanned Assets Role (ADSScannedAssetsRole-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the ADS Scanned Assets Role (ADSScannedAssetsRole-{suffix}) in the Agentless Disk Scanning (ADS) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix

Custom Azure RBAC role granting read access to compute inventory and disks, and time-limited read access to the contents of a managed disk.

Created when: ADS capability enabled.
Assigned to: Cortex Service Principal.
Assignment scope: Matches the onboarded scope.
Used by: ADS during discovery and at the start of a scan run, to:

- Identify which virtual machines and images are in scope.

- Locate the disks to snapshot.

- Obtain temporary read access to that disk's contents.

|

**`ADSScannedAssetsRole-{suffix}` permissions:**

| Permission | Description |
|---|---|
| Microsoft.Compute/virtualMachines/read | Enable reading VM configurations. Cortex uses this to inventory virtual machines and identify those requiring security scanning. |
| Microsoft.Compute/images/read | Read managed images in order to create disks for image scanning. Cortex uses this to inventory managed VM images and identify those requiring security assessment and vulnerability scanning as part of agentless disk scanning operations. |
| Microsoft.Compute/galleries/images/read | Read gallery images in order to create disks for image scanning. Cortex uses this to inventory VM images and identify those requiring security assessment and vulnerability scanning as part of agentless disk scanning operations. |
| Microsoft.Compute/galleries/images/versions/read | Read gallery image version details within Cortex-managed resource groups. Cortex uses this to track the status of temporary image versions created during image scanning operations. |
| Microsoft.Compute/disks/beginGetAccess/action | Issue a time-limited SAS URL that begins to grant read access to the contents of a managed disk. This is how the scanner reads disk data to assess it for vulnerabilities, so it is a data-access grant rather than a metadata read. The access is time-limited and read-only, and Cortex can delete or modify resources only within its own resource group. |
| Microsoft.Compute/disks/read | Read customer disk metadata and properties across the onboarded subscription. Cortex needs this read access to locate the disks it snapshots for scanning, and to identify disk states such as dangling disks for accurate inventory. This is read-only access to disk information, not to disk contents. |
