---
description: >-
  Review the Oracle Cloud Infrastructure (OCI) permissions that Cortex Cloud
  requests for the Dynamic group permissions in the Registry Scan capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Dynamic group permissions

These policy statements grant the `registry-scan` dynamic group the access that registry scanning needs in your OCI tenancy. The following table lists each statement, its scope, and its purpose:

| Permission                                                          | Scope                    | Purpose                                                  |
| ------------------------------------------------------------------- | ------------------------ | -------------------------------------------------------- |
| Allow dynamic-group registry-scan to manage buckets in tenancy      | Tag-scoped (project\_id) | Manage Object Storage buckets for scan artifacts/results |
| Allow dynamic-group registry-scan to manage objects in tenancy      | Tag-scoped (project\_id) | Upload/download image layers, manifests, and reports     |
| Allow dynamic-group registry-scan to read secret-bundles in tenancy | Tag-scoped (project\_id) | Retrieve registry credentials from OCI Vault             |
| Endorse dynamic-group registry-scan to read repos in any-tenancy    | Cross-tenancy            | Allow cross-tenancy image pulls for scans                |
