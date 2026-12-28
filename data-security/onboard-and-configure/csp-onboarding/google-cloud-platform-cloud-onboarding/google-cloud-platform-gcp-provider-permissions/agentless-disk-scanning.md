---
description: >-
  Review the Google Cloud Platform (GCP) Agentless Disk Scanning permissions
  that Cortex Data Security requests during cloud onboarding, organized by role
  and policy.
tags:
  - cortex-data-security
---

# Agentless Disk Scanning permissions

These permissions allow Cortex Data Security to perform agentless vulnerability scanning of GCP Compute Engine disks without ever accessing the live instance or the data on it. During a scan, Cortex Data Security creates a temporary point-in-time snapshot, mounts it read-only on a Cortex Data Security scanner VM, and deletes it when the scan completes.

The permissions are bundled into custom roles created during onboarding in your Google Cloud environment:

* `ADSConnectorRole`, used by the Cortex Data Security service account to create, label, and delete the temporary resources.
* `ADSOutpostRole`, used by the Cortex Data Security outpost scanner to attach snapshots in read-only mode.
* `ADSScannedAssetsRole`, for creating a point-in-time snapshot for agentless scanning.

**Conditions for these roles**

The `ADSConnectorRole` and `ADSOutpostRole` permissions under this capability are restricted by an IAM condition that limits the effect to Compute Engine disks and snapshots whose names start with the `cortex-scan-` prefix. Cortex Data Security cannot read, modify, or delete any disk or snapshot that does not carry this prefix, including your existing production resources. The exact condition expression applied to each binding is: `(resource.name.extract("snapshots/{end}").startsWith("cortex-scan-") || resource.name.extract("disks/{end}").startsWith("cortex-scan-")) && resource.service == "compute.googleapis.com"`

The `ADSScannedAssetsRole` is intentionally unconditioned because it targets the source disk.

The following table lists the roles and policies that Cortex Data Security uses for Agentless Disk Scanning:

| Role or policy                                                       | Description                                                                                                                                |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| [ADSConnectorRole](agentless-disk-scanning/adsconnectorrole)         | –                                                                                                                                          |
| [ADSScannedAssetsRole](agentless-disk-scanning/adsscannedassetsrole) | This role holds the single permission Cortex Data Security needs to read your source disk when creating a snapshot for agentless scanning. |
| [ADSOutpostRole](agentless-disk-scanning/adsoutpostrole)             | –                                                                                                                                          |
