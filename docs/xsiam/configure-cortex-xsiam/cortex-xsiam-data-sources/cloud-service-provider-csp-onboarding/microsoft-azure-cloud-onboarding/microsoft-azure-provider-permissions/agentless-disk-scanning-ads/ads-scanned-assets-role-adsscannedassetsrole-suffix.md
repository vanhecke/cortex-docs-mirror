# ADS Scanned Assets Role (ADSScannedAssetsRole-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Agentless Disk Scanning (ADS) permissions > ADS Scanned Assets Role (ADSScannedAssetsRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the ADS Scanned Assets Role (ADSScannedAssetsRole-{suffix}) in the Agentless Disk Scanning (ADS) capability.

Custom Azure RBAC role granting read access to compute inventory and disks, and time-limited read access to the contents of a managed disk.

- Created when: ADS capability enabled.
- Assigned to: Cortex XSIAM Service Principal.
- Assignment scope: Matches the onboarded scope.
- Used by: Identify which virtual machines and images are in scope.
- Used by: Locate the disks to snapshot.
- Used by: Obtain temporary read access to that disk's contents.

**`ADSScannedAssetsRole-{suffix}` permissions:**

| Permission | Description |
| --- | --- |
| Microsoft.Compute/virtualMachines/read | Enable reading VM configurations. Cortex XSIAM uses this to inventory virtual machines and identify those requiring security scanning. |
| Microsoft.Compute/images/read | Read managed images in order to create disks for image scanning. Cortex XSIAM uses this to inventory managed VM images and identify those requiring security assessment and vulnerability scanning as part of agentless disk scanning operations. |
| Microsoft.Compute/galleries/images/read | Read gallery images in order to create disks for image scanning. Cortex XSIAM uses this to inventory VM images and identify those requiring security assessment and vulnerability scanning as part of agentless disk scanning operations. |
| Microsoft.Compute/galleries/images/versions/read | Read gallery image version details within Cortex XSIAM-managed resource groups. Cortex XSIAM uses this to track the status of temporary image versions created during image scanning operations. |
| Microsoft.Compute/disks/beginGetAccess/action | Issue a time-limited SAS URL that begins to grant read access to the contents of a managed disk. This is how the scanner reads disk data to assess it for vulnerabilities, so it is a data-access grant rather than a metadata read. The access is time-limited and read-only, and Cortex XSIAM can delete or modify resources only within its own resource group. |
| Microsoft.Compute/disks/read | Read customer disk metadata and properties across the onboarded subscription. Cortex XSIAM needs this read access to locate the disks it snapshots for scanning, and to identify disk states such as dangling disks for accurate inventory. This is read-only access to disk information, not to disk contents. |
