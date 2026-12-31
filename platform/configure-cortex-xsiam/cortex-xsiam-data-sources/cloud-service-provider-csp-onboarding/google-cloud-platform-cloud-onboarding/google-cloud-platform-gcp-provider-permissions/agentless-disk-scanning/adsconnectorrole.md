# ADSConnectorRole
> Review the Google Cloud Platform (GCP) permissions that Cortex requests for the ADSConnectorRole role in the Agentless Disk Scanning capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsconnectorrole, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsconnectorrole, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsconnectorrole, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsconnectorrole, data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsconnectorrole

The following table lists the permissions in the `ADSConnectorRole` role and their purposes:

[only XSIAM XDR CLOUD-PM]

| Permission | Purpose |
|---|---|
| compute.disks.create | Create Compute Engine disks. Cortex uses this permission to create temporary disks from snapshots during the agentless scanning process. These disks are prefixed with `cortex-scan-` and are automatically cleaned up after scanning completes. |
| compute.disks.delete | Delete Compute Engine disks. Cortex uses this permission to clean up temporary disks created during the agentless scanning process, ensuring no residual resources remain in the environment. |
| compute.disks.get | Retrieve metadata for Compute Engine disks. Cortex uses this permission to verify the properties and status of temporary disks (prefixed with `cortex-scan-`) during the scanning workflow. |
| compute.disks.setLabels | Set labels on Compute Engine disks. Cortex uses this permission to tag temporary scanning disks for cost visibility, identification, and lifecycle management. |
| compute.images.get | Retrieve metadata for Compute Engine images. Cortex uses this permission to access image information required to create temporary disks during the scanning process. |
| compute.snapshots.create | Authorize creating of a Compute Engine snapshot resource. Cortex uses this permission to initiate and store temporary point-in-time snapshot metadata required for agentless scanning. Unlike compute.disks.createSnapshot, which extracts the underlying disk data, this permission registers the snapshot object itself. |
| compute.snapshots.delete | Delete Compute Engine snapshots. Cortex uses this permission to clean up temporary snapshots after scanning is complete, ensuring no residual data remains in the environment. |
| compute.snapshots.get | Retrieve metadata for Compute Engine snapshots. Cortex uses this permission to monitor snapshot creation status and verify properties during the scanning workflow. |
| compute.snapshots.setLabels | Set labels on Compute Engine snapshots. Cortex uses this permission to tag temporary scanning snapshots for cost visibility, tracking, and automated cleanup. |

[/only]

[only CLOUD-RT DSPM]

| Permission | Purpose |
|---|---|
| compute.disks.create | Create Compute Engine disks. Cortex uses this permission to create temporary disks from snapshots during the agentless scanning process. These disks are prefixed with `cortex-scan-` and are automatically cleaned up after scanning completes. |
| compute.disks.delete | Delete Compute Engine disks. Cortex uses this permission to clean up temporary disks created during the agentless scanning process, ensuring no residual resources remain in the environment. |
| compute.disks.get | Retrieve metadata for Compute Engine disks. Cortex uses this permission to verify the properties and status of temporary disks (prefixed with `cortex-scan-`) during the scanning workflow. |
| compute.disks.setLabels | Set labels on Compute Engine disks. Cortex uses this permission to tag temporary scanning disks for cost visibility, identification, and lifecycle management. |
| compute.images.get | Retrieve metadata for Compute Engine images. Cortex uses this permission to access image information required to create temporary disks during the scanning process. |
| compute.snapshots.create | Authorize creation of a Compute Engine snapshot resource. Cortex uses this permission to initiate and store temporary point-in-time snapshot metadata required for agentless scanning. Unlike compute.disks.createSnapshot, which extracts the underlying disk data, this permission registers the snapshot object itself. Snapshots are prefixed with `cortex-scan-` . |
| compute.snapshots.delete | Delete Compute Engine snapshots. Cortex uses this permission to clean up temporary snapshots after scanning is complete, ensuring no residual data remains in the environment. |
| compute.snapshots.get | Retrieve metadata for Compute Engine snapshots. Cortex uses this permission to monitor snapshot creation status and verify properties during the scanning workflow. |
| compute.snapshots.setLabels | Set labels on Compute Engine snapshots. Cortex uses this permission to tag temporary scanning snapshots for cost visibility, tracking, and automated cleanup. |

[/only]
