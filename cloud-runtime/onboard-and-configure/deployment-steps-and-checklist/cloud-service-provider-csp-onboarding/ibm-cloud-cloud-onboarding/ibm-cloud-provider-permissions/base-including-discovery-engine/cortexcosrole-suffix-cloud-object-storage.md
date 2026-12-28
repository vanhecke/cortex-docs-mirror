---
description: >-
  Review the IBM Cloud permissions that Cortex Cloud requests for the
  CortexCosRole{SUFFIX} (Cloud Object Storage) role in the Base (including
  Discovery Engine) capability.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# CortexCosRole{SUFFIX} (Cloud Object Storage)

This custom role lets Cortex Cloud read the security configuration of Cloud Object Storage buckets. It can't read or change the objects stored in your buckets.

| Permission                                              | Purpose                                                                                                                           |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `cloud-object-storage.bucket.list_bucket_crn`           | List bucket CRNs. Cortex Cloud uses this to inventory Cloud Object Storage buckets for asset discovery.                           |
| `cloud-object-storage.bucket.get_firewall`              | Read bucket firewall rules. Cortex Cloud uses this to assess network access restrictions on buckets.                              |
| `cloud-object-storage.bucket.get_activity_tracking`     | Read bucket activity tracking configuration. Cortex Cloud uses this to verify that bucket access is logged for auditing.          |
| `cloud-object-storage.bucket.get_metrics_monitoring`    | Read bucket metrics monitoring configuration. Cortex Cloud uses this to verify observability of bucket usage.                     |
| `cloud-object-storage.bucket.get_protection_management` | Read bucket protection management settings, such as retention and immutability. Cortex Cloud uses this to assess data protection. |
| `cloud-object-storage.bucket.get_versioning`            | Read bucket versioning status. Cortex Cloud uses this to assess data protection and recoverability.                               |
