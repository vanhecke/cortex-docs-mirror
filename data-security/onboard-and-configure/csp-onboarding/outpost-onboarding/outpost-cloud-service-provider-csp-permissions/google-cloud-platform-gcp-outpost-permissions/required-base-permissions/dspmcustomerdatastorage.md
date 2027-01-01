---
description: >-
  Review the Google Cloud permissions that Cortex Data Security uses to export
  data for DSPM scans in an outpost.
tags:
  - cortex-data-security
---

# Customer data bucket export role (dspmCustomerDataStorage\_{suffix})

Custom IAM role that lets Google Cloud services write exported data to the outpost's customer data buckets. DSPM scans the exported data from the buckets.

|                  |                                                             |
| ---------------- | ----------------------------------------------------------- |
| Created          | For every outpost.                                          |
| Assigned to      | The Cortex Data Security service account (`cortex-engine`). |
| Assignment scope | The outpost's customer data buckets only.                   |
| Used by          | Google Cloud services that export data for DSPM scans.      |

**`dspmCustomerDataStorage_{suffix}` permissions:**

| Permission               | Purpose                                                                                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `storage.objects.delete` | Delete objects. This is used to remove temporary files, logs, or scan results from the artifact bucket once they have been processed or are no longer needed. |
