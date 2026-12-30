# Agentless Disk Scanning (ADS) permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Agentless Disk Scanning (ADS) permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure Agentless Disk Scanning (ADS) permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

The Agentless Disk Scanning (ADS) permissions enable Cortex XSIAM to securely analyze virtual machine workloads and storage resources without installing software agents. These permissions grant the necessary access to create temporary snapshots, manage disk copies, and inventory VM metadata, allowing Cortex XSIAM to perform deep vulnerability scanning while keeping production environments completely untouched.

ADS access is split into three roles so that the permissions which create and destroy resources are confined to a resource group Cortex XSIAM owns, while the permissions that reach across your estate are kept as narrow as possible.

* The `ADSScannedAssetsRole` and `ADSOutpostRole` roles apply across the onboarded subscription or management group, and neither can delete anything.
* The `ADSEphemeralResourcesRole` role holds every permission that writes or deletes a disk, snapshot, or gallery image, and is confined to the Cortex XSIAM-created resource group. Because that role is scoped to that resource group alone, Cortex XSIAM cannot delete a disk, snapshot, or image anywhere else in your environment.

The following table lists the roles and policies that Cortex XSIAM uses for Agentless Disk Scanning (ADS):

| Role or policy | Description | Created when |
| --- | --- | --- |
| [ADS Scanned Assets Role (ADSScannedAssetsRole-{suffix})](agentless-disk-scanning-ads/ads-scanned-assets-role-adsscannedassetsrole-suffix.md) | Custom Azure RBAC role granting read access to compute inventory and disks, and time-limited read access to the contents of a managed disk. | ADS capability enabled. |
| [ADS Outpost Role (ADSOutpostRole-{suffix})](agentless-disk-scanning-ads/ads-outpost-role-adsoutpostrole-suffix.md) | Custom Azure RBAC role granting read access to snapshots. | ADS capability enabled. |
| [ADS Ephemeral Resources Role (ADSEphemeralResourcesRole-{suffix})](agentless-disk-scanning-ads/ads-ephemeral-resources-role-adsephemeralresourcesrole-suffix.md) | Custom Azure RBAC role granting read, write, and delete access to the temporary disks, snapshots, and gallery images that a scan creates and removes. | ADS capability enabled. |
