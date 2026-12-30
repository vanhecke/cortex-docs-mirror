---
description: >-
  Review the Google Cloud Platform (GCP) outpost permissions that Cortex Cloud
  requests for the dspmBigQuery role in the DSPM module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# dspmBigQuery

The following GCP permissions are granted by the `dspmBigQuery` role.

| Permission             | Description                                                                                                                                                                                                                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bigquery.jobs.create` | Create an export job. This allows the outpost to transfer data from BigQuery to Google Cloud Storage (GCS). This is necessary to facilitate efficient data scanning and classification by moving data to a temporary staging area for analysis without impacting the live dataset. |
