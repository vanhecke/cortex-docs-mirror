---
description: >-
  Review the IBM Cloud permissions that Cortex XSIAM requests for the
  CortexCosRole{SUFFIX} (Cloud Object Storage) role in the Base (including
  Discovery Engine) capability.
tags:
  - cortex-xsiam
  - data-ingestion
  - onboarding
---

# CortexCosRole{SUFFIX} (Cloud Object Storage)

This custom role lets Cortex XSIAM read the security configuration of Cloud Object Storage buckets. It can't read or change the objects stored in your buckets.

| Permission                                              | Purpose                                                                                                                           |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `cloud-object-storage.bucket.list_bucket_crn`           | List bucket CRNs. Cortex XSIAM uses this to inventory Cloud Object Storage buckets for asset discovery.                           |
| `cloud-object-storage.bucket.get_firewall`              | Read bucket firewall rules. Cortex XSIAM uses this to assess network access restrictions on buckets.                              |
| `cloud-object-storage.bucket.get_activity_tracking`     | Read bucket activity tracking configuration. Cortex XSIAM uses this to verify that bucket access is logged for auditing.          |
| `cloud-object-storage.bucket.get_metrics_monitoring`    | Read bucket metrics monitoring configuration. Cortex XSIAM uses this to verify observability of bucket usage.                     |
| `cloud-object-storage.bucket.get_protection_management` | Read bucket protection management settings, such as retention and immutability. Cortex XSIAM uses this to assess data protection. |
| `cloud-object-storage.bucket.get_versioning`            | Read bucket versioning status. Cortex XSIAM uses this to assess data protection and recoverability.                               |
