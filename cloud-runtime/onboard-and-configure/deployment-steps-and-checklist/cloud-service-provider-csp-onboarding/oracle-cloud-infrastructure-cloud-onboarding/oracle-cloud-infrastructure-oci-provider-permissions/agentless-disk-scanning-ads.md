---
description: >-
  Review the Oracle Cloud Infrastructure (OCI) Agentless Disk Scanning (ADS)
  permissions that Cortex Cloud requests during cloud onboarding, organized by
  role and policy.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Agentless Disk Scanning (ADS) permissions

Agentless disk scanning (ADS) permissions are policy statements that admit the `CortexOutpostGroup` group of the `CortexOutpost` tenancy to your OCI tenancy for disk scanning. The following table lists each statement, its scope, and its purpose:

| Permission                                                                                                                                                                                 | Scope                                                                        | Purpose                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Admit group CortexOutpostGroup of tenancy CortexOutpost to use volumes in tenancy                                                                                                          | In tenancy                                                                   | Allow creation of backups from volumes                                        |
| Admit group CortexOutpostGroup of tenancy CortexOutpost to use key-delegate in tenancy                                                                                                     | In tenancy                                                                   | Re-encrypt backups during copy/restore operations                             |
| Admit group CortexOutpostGroup of tenancy CortexOutpost to associate keys in tenancy with volumes in tenancy CortexOutpost                                                                 | Volumes in tenancy                                                           | Associate encryption keys with volumes during backup/restore                  |
| Admit group CortexOutpostGroup of tenancy CortexOutpost to use tag-namespaces in tenancy                                                                                                   | In tenancy                                                                   | Enable tagging for permission scoping, resource tracking, and cost visibility |
| Admit group CortexOutpostGroup of tenancy CortexOutpost to manage boot-volume-backups in tenancy where request.operation != 'DeleteBootVolumeBackup'                                       | Excludes delete                                                              | Allow full management of boot volume backups except deletion                  |
| Admit group CortexOutpostGroup of tenancy CortexOutpost to manage boot-volume-backups in tenancy where target.resource.tag.cortex\_m-o-lcaas\_id.panw\_capability = 'cortex-scan-platform' | Only boot-volume-backups tagged with panw\_capability = cortex-scan-platform | Restrict deletion to Cortex Cloud scan-related resources only                 |
| Admit group CortexOutpostGroup of tenancy CortexOutpost to read all-resources in tenancy                                                                                                   | In tenancy                                                                   | Read-only access to all resources                                             |
