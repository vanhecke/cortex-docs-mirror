# ADS Ephemeral Resources Role (ADSEphemeralResourcesRole-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the ADS Ephemeral Resources Role (ADSEphemeralResourcesRole-{suffix}) in the Agentless Disk Scanning (ADS) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-ephemeral-resources-role-adsephemeralresourcesrole-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-ephemeral-resources-role-adsephemeralresourcesrole-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-ephemeral-resources-role-adsephemeralresourcesrole-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-ephemeral-resources-role-adsephemeralresourcesrole-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads/ads-ephemeral-resources-role-adsephemeralresourcesrole-suffix

Custom Azure RBAC role granting read, write, and delete access to the temporary disks, snapshots, and gallery images that a scan creates and removes.

[only XSIAM XDR CLOUD-PM DSPM]

Created when: ADS capability enabled.
Assigned to: Cortex Service Principal.
Assignment scope: The Cortex-created resource group only. This is narrower than the onboarded scope.
Used by: ADS during a scan run, to:

[/only]

[only CLOUD-RT]

Created when: ADS capability enabled.
Assigned to: Cortex Cloud Service Principal.
Assignment scope: The Cortex Cloud-created resource group only. This is narrower than the onboarded scope.
Used by: Cortex Cloud ADS during a scan run, to:

[/only]

- Copy a snapshot into a gallery image version.

- Materialize that image as a temporary disk which is attached to a scanner instance at launch.

- Delete the temporary disk, snapshot, and image version on completion.

|

**`ADSEphemeralResourcesRole-{suffix}`** **permissions:**

| Permission | Description |
|---|---|
| Microsoft.Compute/disks/write | Create the temporary disk that a scanner instance reads during a scan. This permission is essential for dynamic scanning and analysis without affecting the live environment. It allows the creation of a temporary disk copy to be analyzed securely by the scanner. |
| Microsoft.Compute/disks/delete | Delete disks after scanning has finished. This action is critical for remediation and resource hygiene, preventing data exfiltration and reducing the attack surface. It ensures that temporary disks used during analysis do not remain as dangling resources. |
| Microsoft.Compute/snapshots/delete | Delete snapshots after scanning has finished. This action is critical for remediation and resource hygiene, preventing data exfiltration and reducing the attack surface. It ensures that temporary snapshots used during analysis do not remain as dangling resources. |
| Microsoft.Compute/snapshots/write | Create a snapshot of a target disk. Cortex uses this to make a temporary, read-only copy of your disk so the scanner can analyze the copy securely without touching your live environment. Snapshots are always written into the Cortex-created resource group. |
| Microsoft.Compute/galleries/images/write | Create temporary gallery image versions within Cortex-managed resource groups. Cortex uses this during legacy image scanning to create temporary image versions that facilitate the scanning process. |
| Microsoft.Compute/galleries/images/delete | Delete temporary gallery images within Cortex-managed resource groups. Cortex uses this to clean up temporary gallery images created during legacy image scanning, ensuring no stale resources remain after analysis is complete. |
| Microsoft.Compute/galleries/images/versions/write | Create temporary gallery image versions within Cortex-managed resource groups. Cortex uses this during legacy image scanning to create temporary image versions that facilitate the scanning process. |
| Microsoft.Compute/galleries/images/versions/delete | Delete temporary gallery image versions after legacy image scanning completes. Cortex uses this to clean up temporary image versions created during the scanning process, ensuring no orphaned resources remain in Cortex-managed resource groups. |
