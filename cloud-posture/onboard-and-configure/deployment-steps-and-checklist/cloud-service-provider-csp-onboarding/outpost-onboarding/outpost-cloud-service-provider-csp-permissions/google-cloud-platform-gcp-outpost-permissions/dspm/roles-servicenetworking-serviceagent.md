---
description: >-
  Review the Google Cloud role that sets up private connections for DSPM scans
  in a Cortex Cloud outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Service Networking Service Agent (roles/servicenetworking.serviceAgent)

Google Cloud predefined role that lets the Service Networking service set up private connections in the outpost project. DSPM uses the private connections to reach Cloud SQL instances.

|                  |                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                       |
| Assigned to      | The Service Networking service agent of the outpost project, which Google Cloud manages. |
| Assignment scope | Outpost project only.                                                                    |
| Used by          | Google Cloud, to set up private connections for DSPM scans.                              |

**`roles/servicenetworking.serviceAgent` permissions:**

| Permission                             | Purpose                                                                                                                                                        |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/servicenetworking.serviceAgent` | Manage private service networking connections. This is required to establish Private Service Access, enabling DSPM to connect securely to Cloud SQL instances. |
