---
description: >-
  Review the Amazon EC2 permissions that Cortex Cloud uses to manage the
  temporary volumes for DSPM scans in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Main outpost role EC2 policy (saas-role-policy-ec2)

Customer-managed policy that lets Cortex Cloud create, attach, and delete the temporary Amazon EBS volumes that DSPM scans. This page lists only the permissions that DSPM uses.

|                  |                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                    |
| Attached to      | The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation). |
| Assignment scope | Outpost account only.                                                                                 |
| Used by          | Cortex Cloud, to manage the temporary volumes for DSPM scans.                                         |

**`saas-role-policy-ec2` permissions:**

| Permission                         | Purpose                                                                                                                                                                                                                                                             | Scope                                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `ec2:AttachVolume`                 | Attach a volume to a scanner VM. This allows the scanner to access the disk data that needs to be analyzed. It is a critical step in the scanning workflow where the scanner inspects the volume's contents for security risks without modifying the original data. | Volumes in the outpost account, only if the request includes the `managed_by: paloaltonetworks` tag |
| `ec2:CreateVolume`                 | Create an EBS volume. This permission is used to create a temporary volume from a snapshot for analysis. It enables the scanner to inspect data in an isolated environment without impacting the performance or integrity of the live production workload.          | Volumes in the outpost account, only if the request includes the `managed_by: paloaltonetworks` tag |
| `ec2:DeleteVolume`                 | Delete an EBS volume. This permission is used to remove the temporary volumes created for analysis after the scan is finished. It ensures that no data artifacts remain in the environment, maintaining security and reducing storage costs.                        | Volumes in the outpost account, only if the request includes the `managed_by: paloaltonetworks` tag |
| `ec2:DescribeVolumeAttribute`      | View volume attributes. This allows Cortex to check specific properties of EBS volumes, such as encryption status or IOPS, to ensure compatibility and correct configuration before attaching them to a scanner.                                                    | Volumes in the outpost account, only if the request includes the `managed_by: paloaltonetworks` tag |
| `ec2:DescribeVolumes`              | List EBS volumes. This permission provides an inventory of volumes in the account, which is necessary to identify the volumes that need to be scanned or to verify the status of temporary volumes created during the process.                                      | All resources                                                                                       |
| `ec2:DescribeVolumesModifications` | View volume modification status. This allows Cortex to track the progress of volume operations, ensuring that volumes are in a stable state before they are attached to scanners or deleted.                                                                        | All resources                                                                                       |
| `ec2:DescribeVolumeStatus`         | View volume status. This permission is used to verify the health and availability of EBS volumes, ensuring that data can be reliably accessed during the scanning process.                                                                                          | All resources                                                                                       |
| `ec2:DetachVolume`                 | Detach a volume from an instance. This permission is used to disconnect the temporary analysis volume from the scanner VM once the scan is complete, enabling the subsequent deletion of the volume.                                                                | Volumes in the outpost account, only if the request includes the `managed_by: paloaltonetworks` tag |
| `ec2:ImportVolume`                 | Import a volume. This permission enables the creation of a volume from an external source or file, supporting specific migration or recovery scanning workflows where data needs to be brought into the environment for analysis.                                   | Volumes in the outpost account, only if the request includes the `managed_by: paloaltonetworks` tag |
| `ec2:ModifyVolume`                 | Modify volume attributes. This permission allows Cortex to adjust volume settings if necessary, such as performance parameters, to optimize the scanning process.                                                                                                   | Volumes in the outpost account, only if the request includes the `managed_by: paloaltonetworks` tag |
