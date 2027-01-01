---
description: >-
  Review the Google Cloud permissions that Cortex Cloud uses to scan BigQuery
  data in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# DSPM BigQuery role (dspmBigQuery\_{suffix})

Custom IAM role that lets Cortex Cloud run BigQuery jobs in the outpost project. The jobs export data so that DSPM can scan it.

|                  |                                                       |
| ---------------- | ----------------------------------------------------- |
| Created          | For every outpost.                                    |
| Assigned to      | The Cortex Cloud service account (`cortex-engine`).   |
| Assignment scope | Outpost project only.                                 |
| Used by          | Cortex Cloud, to export BigQuery data for DSPM scans. |

**`dspmBigQuery_{suffix}` permissions:**

| Permission             | Purpose                                                                                                                                                                                                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bigquery.jobs.create` | Create an export job. This allows the outpost to transfer data from BigQuery to Google Cloud Storage (GCS). This is necessary to facilitate efficient data scanning and classification by moving data to a temporary staging area for analysis without impacting the live dataset. |
