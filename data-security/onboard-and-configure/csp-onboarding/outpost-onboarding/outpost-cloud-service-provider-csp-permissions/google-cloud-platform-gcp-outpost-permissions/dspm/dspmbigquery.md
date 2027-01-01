---
description: >-
  Review the Google Cloud permissions that Cortex Data Security uses to scan
  BigQuery data in an outpost.
tags:
  - cortex-data-security
---

# DSPM BigQuery role (dspmBigQuery\_{suffix})

Custom IAM role that lets Cortex Data Security run BigQuery jobs in the outpost project. The jobs export data so that DSPM can scan it.

|                  |                                                               |
| ---------------- | ------------------------------------------------------------- |
| Created          | For every outpost.                                            |
| Assigned to      | The Cortex Data Security service account (`cortex-engine`).   |
| Assignment scope | Outpost project only.                                         |
| Used by          | Cortex Data Security, to export BigQuery data for DSPM scans. |

**`dspmBigQuery_{suffix}` permissions:**

| Permission             | Purpose                                                                                                                                                                                                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bigquery.jobs.create` | Create an export job. This allows the outpost to transfer data from BigQuery to Google Cloud Storage (GCS). This is necessary to facilitate efficient data scanning and classification by moving data to a temporary staging area for analysis without impacting the live dataset. |
