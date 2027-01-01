---
description: >-
  Review the Google Cloud role that the Cortex Cloud DSPM scanner uses to
  connect to Cloud SQL in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Cloud SQL Client (roles/cloudsql.client)

Google Cloud predefined role that lets the DSPM scanner connect to the Cloud SQL instances in the outpost project.

|                  |                                                                   |
| ---------------- | ----------------------------------------------------------------- |
| Created          | For every outpost.                                                |
| Assigned to      | The DSPM scanner service account (`dspm-scan-runner`).            |
| Assignment scope | Outpost project only.                                             |
| Used by          | The DSPM scanner VMs, to connect to the databases that they scan. |

**`roles/cloudsql.client` permissions:**

| Permission              | Purpose                                                                                                                                                                                               |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/cloudsql.client` | Connect to and execute data operations on Cloud SQL databases. This allows the scanner to authenticate and interact with Cloud SQL instances to perform security assessments and data classification. |
