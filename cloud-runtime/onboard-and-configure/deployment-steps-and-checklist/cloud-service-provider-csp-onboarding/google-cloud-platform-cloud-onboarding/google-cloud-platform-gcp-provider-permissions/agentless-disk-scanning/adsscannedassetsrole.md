---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Cloud requests
  for the ADSScannedAssetsRole role in the Agentless Disk Scanning capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# ADSScannedAssetsRole

This role holds the single permission Cortex Cloud needs to read your source disk when creating a snapshot for agentless scanning. It is granted to the Cortex Cloud service account (the Platform Service Account) at the project, folder, or organization level, depending on your onboarding scope. Unlike the other agentless disk scanning roles, this role has no `cortex-scan-` name condition, because Google Cloud evaluates against the source disk you scan, which keeps its own name.

| Permission                   | Purpose                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| compute.disks.createSnapshot | Read and copy the raw block data of a Compute Engine source disk to capture it into a point-in-time snapshot. Cortex Cloud uses this permission during agentless disk scanning to read the actual disk contents of the instance being scanned. While `compute.snapshots.create` (granted separately in the `ADSConnectorRole`) manages the snapshot object, this permission grants access to the underlying disk data being captured. Cortex Cloud isolates this permission in its own role so the grant covers only snapshot creation from a disk, and does not allow modifying or deleting your disks. This lets Cortex Cloud scan the disks of your running instances for vulnerabilities without an agent and without accessing the live instance, so your original disks and data stay unchanged. |
