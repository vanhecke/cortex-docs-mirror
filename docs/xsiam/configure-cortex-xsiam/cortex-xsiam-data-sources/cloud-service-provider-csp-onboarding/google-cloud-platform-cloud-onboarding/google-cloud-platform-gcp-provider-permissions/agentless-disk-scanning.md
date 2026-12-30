# Agentless Disk Scanning permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Google Cloud Platform onboarding > Google Cloud Platform (GCP) provider permissions > Agentless Disk Scanning permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) Agentless Disk Scanning permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

These permissions allow Cortex XSIAM to perform agentless vulnerability scanning of GCP Compute Engine disks without ever accessing the live instance or the data on it. During a scan, Cortex XSIAM creates a temporary point-in-time snapshot, mounts it read-only on a Cortex XSIAM scanner VM, and deletes it when the scan completes.

The permissions are bundled into custom roles created during onboarding in your Google Cloud environment:

* `ADSConnectorRole`, used by the Cortex XSIAM service account to create, label, and delete the temporary resources.
* `ADSOutpostRole`, used by the Cortex XSIAM outpost scanner to attach snapshots in read-only mode.
* `ADSScannedAssetsRole`, for creating a point-in-time snapshot for agentless scanning.

**Conditions for these roles**

The `ADSConnectorRole` and `ADSOutpostRole` permissions under this capability are restricted by an IAM condition that limits the effect to Compute Engine disks and snapshots whose names start with the `cortex-scan-` prefix. Cortex XSIAM cannot read, modify, or delete any disk or snapshot that does not carry this prefix, including your existing production resources. The exact condition expression applied to each binding is: `(resource.name.extract("snapshots/{end}").startsWith("cortex-scan-") || resource.name.extract("disks/{end}").startsWith("cortex-scan-")) && resource.service == "compute.googleapis.com"`

The `ADSScannedAssetsRole` is intentionally unconditioned because it targets the source disk.

The following table lists the roles and policies that Cortex XSIAM uses for Agentless Disk Scanning:

| Role or policy | Description |
| --- | --- |
| [ADSConnectorRole](agentless-disk-scanning/adsconnectorrole.md) | – |
| [ADSScannedAssetsRole](agentless-disk-scanning/adsscannedassetsrole.md) | This role holds the single permission Cortex XSIAM needs to read your source disk when creating a snapshot for agentless scanning. |
| [ADSOutpostRole](agentless-disk-scanning/adsoutpostrole.md) | – |
