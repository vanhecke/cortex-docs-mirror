---
description: >-
  Review the Google Cloud permissions that Cortex Data Security and the outpost
  scanners use to exchange scan data through a storage bucket.
tags:
  - cortex-data-security
---

# Scan runner bucket role (scanRunnerBucketRole\_{suffix})

Custom IAM role that lets Cortex Data Security and the scanner VMs exchange scan data through the outpost's communication bucket. The scanner VMs don't connect to Cortex Data Security directly. They write their results to the bucket, and Cortex Data Security collects the results from it.

|                  |                                                                                                                                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                                                                                                                                              |
| Assigned to      | The Cortex Data Security service account (`cortex-engine`), the scanner service accounts (`scan-runner`, `dspm-scan-runner`, `registry-scan-runner`, and `scanner-of-runner`), and the proxy service account (`outpost-proxy`). |
| Assignment scope | The outpost's communication bucket only. The proxy service account can access only objects under `output/logs/`.                                                                                                                |
| Used by          | Cortex Data Security and the scanner VMs, to exchange scan data. The proxy VM, to write its logs.                                                                                                                               |

{% hint style="info" %}
**Note:** If **Outpost networking** is set to **Egress routing off**, the outpost has no proxy VM, so the template doesn't create the `outpost-proxy` service account.
{% endhint %}

**`scanRunnerBucketRole_{suffix}` permissions:**

| Permission               | Purpose                                                                                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `storage.objects.create` | Create or upload objects. This allows the scanner to write scan results, logs, or other artifacts to the designated communication or customer-data buckets.   |
| `storage.objects.delete` | Delete objects. This is used to remove temporary files, logs, or scan results from the artifact bucket once they have been processed or are no longer needed. |
| `storage.objects.list`   | List objects. This allows the DSPM service to list objects written by GCP managed services to the customer-data bucket, facilitating data discovery.          |
