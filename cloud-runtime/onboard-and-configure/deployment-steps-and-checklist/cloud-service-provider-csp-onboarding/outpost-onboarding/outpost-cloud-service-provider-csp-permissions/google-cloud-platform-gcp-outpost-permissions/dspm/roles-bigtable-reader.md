---
description: >-
  Review the Google Cloud role that the Cortex Cloud DSPM scanner uses to read
  Bigtable data in an outpost.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Bigtable Reader (roles/bigtable.reader)

Google Cloud predefined role that lets the DSPM scanner read Bigtable tables in the outpost project. The role is read-only.

|                  |                                                        |
| ---------------- | ------------------------------------------------------ |
| Created          | For every outpost.                                     |
| Assigned to      | The DSPM scanner service account (`dspm-scan-runner`). |
| Assignment scope | Outpost project only.                                  |
| Used by          | The DSPM scanner VMs, to read Bigtable data.           |

**`roles/bigtable.reader` permissions:**

| Permission              | Purpose                                                                                                                                                                                                               |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/bigtable.reader` | Read all data and metadata from Bigtable tables. This permission enables Data Security Posture Management (DSPM) scanners to access and classify data residing in Bigtable instances within the customer environment. |
