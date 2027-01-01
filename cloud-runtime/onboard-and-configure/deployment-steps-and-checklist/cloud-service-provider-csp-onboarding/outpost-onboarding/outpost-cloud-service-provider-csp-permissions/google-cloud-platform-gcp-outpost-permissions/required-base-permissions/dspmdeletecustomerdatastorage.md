---
description: >-
  Review the Google Cloud permissions that Cortex Cloud uses to delete exported
  data from an outpost.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Customer data bucket delete role (dspmDeleteCustomerDataStorage\_{suffix})

Custom IAM role that lets Cortex Cloud delete exported data from the outpost's customer data buckets. Cortex Cloud deletes the data as soon as it is no longer needed, instead of waiting for the bucket's lifecycle rule.

|                  |                                                         |
| ---------------- | ------------------------------------------------------- |
| Created          | For every outpost.                                      |
| Assigned to      | The Cortex Cloud service account (`cortex-engine`).     |
| Assignment scope | The outpost's customer data buckets only.               |
| Used by          | Cortex Cloud, to remove exported data after DSPM scans. |

**`dspmDeleteCustomerDataStorage_{suffix}` permissions:**

| Permission               | Purpose                                                                                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `storage.objects.delete` | Delete objects. This is used to remove temporary files, logs, or scan results from the artifact bucket once they have been processed or are no longer needed. |
