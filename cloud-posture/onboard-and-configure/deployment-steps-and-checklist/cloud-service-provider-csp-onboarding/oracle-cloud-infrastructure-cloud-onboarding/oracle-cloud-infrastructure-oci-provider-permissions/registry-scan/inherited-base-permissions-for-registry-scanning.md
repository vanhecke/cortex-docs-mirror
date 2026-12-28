---
description: >-
  Review the Oracle Cloud Infrastructure (OCI) permissions that Cortex Cloud
  requests for the Inherited base permissions for registry scanning in the
  Registry scan capability.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Inherited base permissions for registry scanning

These policy statements are base permissions that registry scanning inherits in your OCI tenancy. The following table lists each statement, its scope, and its purpose:

| Permission                                                                   | Scope                    | Purpose                                             |
| ---------------------------------------------------------------------------- | ------------------------ | --------------------------------------------------- |
| Allow any-user to manage buckets in tenancy                                  | Tag-scoped (project\_id) | Create/manage buckets for scan data                 |
| Allow any-user to manage objects in tenancy                                  | Tag-scoped (project\_id) | Read/write objects (artifacts, logs, results)       |
| Allow any-user to use keys in tenancy                                        | Tag-scoped (project\_id) | Decrypt secrets for registry access                 |
| Allow any-user to manage secret-versions in tenancy                          | Tag-scoped (project\_id) | Rotate credentials and manage secret versions       |
| Allow any-user to manage secrets in tenancy                                  | Tag-scoped (project\_id) | Create/update secrets for scanners                  |
| Allow any-user to manage secret-family in tenancy                            | Tag-scoped (project\_id) | Broader secret-management rights                    |
| Allow any-user to manage vaults in tenancy                                   | Tag-scoped (project\_id) | Create/administer Vaults for key and secret storage |
| Allow any-user to inspect tag-family in tenancy                              | Global                   | Discover tag namespaces/definitions                 |
| Allow any-user to use tag-family (namespace=cortex\_cloud, managed\_by=PANW) | Restricted               | Restrict tag usage to Palo Alto-managed groups      |
| Endorse any-group to use tag-namespaces in any-tenancy                       | Cross-tenancy            | Allow tag namespace usage across tenancies          |
