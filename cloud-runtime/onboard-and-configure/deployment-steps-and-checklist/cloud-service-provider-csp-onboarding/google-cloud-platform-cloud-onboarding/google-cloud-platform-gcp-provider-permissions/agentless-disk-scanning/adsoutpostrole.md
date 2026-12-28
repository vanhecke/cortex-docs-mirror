---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Cloud requests
  for the ADSOutpostRole role in the Agentless Disk Scanning capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# ADSOutpostRole

The following table lists the permissions in the `ADSOutpostRole` role and their purposes:

| Permission                    | Purpose                                                                                                                                                                                         |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| compute.snapshots.useReadOnly | Attach a snapshot to a scanner VM in read-only mode. This permission allows the Outpost service account to inspect snapshot contents for security analysis without modifying the original data. |
