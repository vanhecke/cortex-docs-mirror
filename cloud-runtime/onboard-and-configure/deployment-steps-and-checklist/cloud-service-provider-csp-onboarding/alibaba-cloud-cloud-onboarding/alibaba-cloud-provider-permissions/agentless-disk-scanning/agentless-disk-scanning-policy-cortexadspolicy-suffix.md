---
description: >-
  Review the Alibaba Cloud permissions that Cortex Cloud requests for the
  Agentless disk scanning policy (CortexADSPolicy-{suffix}) in the Agentless
  disk scanning capability.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Agentless disk scanning policy (CortexADSPolicy-{suffix})

This custom RAM policy grants the Cortex Cloud platform role the permissions to create, share, and delete the temporary snapshots and image copies used for scanning. Every write and delete permission is scoped to resources in the onboarded account that carry the `managed_by: paloaltonetworks` tag, so Cortex Cloud can modify or delete only the snapshots and images that it creates.

|                   |                                                                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Created when      | Account onboarding, when you enable agentless disk scanning.                                                                             |
| Assigned to       | The base Cortex Cloud platform role, `CortexPlatformRole-{suffix}`.                                                                      |
| Assignment scope  | Alibaba Cloud account.                                                                                                                   |
| Used by           | Cortex Cloud agentless disk scanning, to create, share, and clean up the temporary snapshots and image copies of the ECS disks it scans. |
| Regional scope    | Each region in scope for the policy actions; Global for the RAM policy (RAM is a global service).                                        |
| Resources created | Custom RAM Policy (`CortexADSPolicy-{suffix}`), RAM Role-Policy Attachment.                                                              |

**`CortexADSPolicy-{suffix}` permissions**

| Permission                                      | Description                                                                                                                                                                                                                                                                                                                                               |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ecs:CreateSnapshot`                            | Create a snapshot of an ECS disk. Cortex Cloud scans the snapshot instead of the running disk, so scanning doesn't affect the performance or availability of your instances. Cortex Cloud can create a snapshot only when it applies the `managed_by: paloaltonetworks` tag in the same request, and it doesn't modify the source disk.                   |
| `ecs:CopySnapshot`                              | Copy a snapshot. Cortex Cloud copies the snapshot to re-encrypt it with the KMS key used for scanning, so that the snapshot can be shared securely with the Cortex Cloud scanning account. Cortex Cloud can copy only snapshots that carry the `managed_by: paloaltonetworks` tag, and the copy must carry the same tag.                                  |
| `ecs:DescribeSnapshots`                         | Read snapshot metadata in the onboarded account. Cortex Cloud uses this to track the status of the snapshots it creates and to confirm that a snapshot is ready to scan. This read-only access doesn't modify any snapshots.                                                                                                                              |
| `ecs:DeleteSnapshot`                            | Delete a snapshot. Cortex Cloud deletes the temporary snapshots after a scan completes, so that they don't remain in your account and add storage costs. Cortex Cloud can delete only snapshots that carry the `managed_by: paloaltonetworks` tag, so it can't delete your own snapshots.                                                                 |
| `ecs:CopyImage`                                 | Copy a custom ECS image. Cortex Cloud copies the image to re-encrypt it with the KMS key used for scanning, so that it can scan the image for vulnerabilities, malware, and secrets. Cortex Cloud can create a copy only when it applies the `managed_by: paloaltonetworks` tag in the same request, and it doesn't modify the source image.              |
| `ecs:DescribeImages`                            | Read custom image metadata in the onboarded account. Cortex Cloud uses this to identify the images to scan and to track the status of the image copies it creates. This read-only access doesn't modify any images.                                                                                                                                       |
| `ecs:DeleteImage`                               | Delete a custom image. Cortex Cloud deletes the temporary image copies after a scan completes, so that they don't remain in your account and add storage costs. Cortex Cloud can delete only images that carry the `managed_by: paloaltonetworks` tag, so it can't delete your own images.                                                                |
| `ecs:TagResources`                              | Add tags to snapshots and images. Cortex Cloud tags the snapshots and image copies it creates with `managed_by: paloaltonetworks`, which limits its write and delete permissions to those resources only. Cortex Cloud can apply only the `managed_by: paloaltonetworks` tag, and only to snapshots and images.                                           |
| `resourcesharing:AssociateResourceShare`        | Add a snapshot to the Cortex Cloud resource share. Cortex Cloud shares the encrypted snapshot with the Cortex Cloud scanning account for the duration of the scan, so the scan runs outside your account and doesn't use your compute resources. This permission is limited to snapshots and doesn't allow Cortex Cloud to share any other resource type. |
| `resourcesharing:DisassociateResourceShare`     | Remove a snapshot from the Cortex Cloud resource share. Cortex Cloud stops sharing the snapshot with the Cortex Cloud scanning account after the scan completes. This permission is limited to snapshots.                                                                                                                                                 |
| `resourcesharing:ListResourceShareAssociations` | Read the associations of the resource shares in the onboarded account. Cortex Cloud uses this to confirm that a snapshot is shared, or no longer shared, with the Cortex Cloud scanning account. This read-only access doesn't modify any resource share.                                                                                                 |
