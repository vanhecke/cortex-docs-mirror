# saas-role-policy-ec2
> Review the Amazon Web Services (AWS) outpost permissions that Cortex XSIAM requests for the saas-role-policy-ec2 policy in the DSPM module.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/saas-role-policy-ec2

[shared B0034]

| Permission | Scope | Used By IAM Roles | Description |
|---|---|---|---|
| `ec2:AttachVolume` | Volumes in the specified AWS account with the `managed_by: paloaltonetworks` | `gcp_saas_role` | Attach a volume to a scanner VM. This allows the scanner to access the disk data that needs to be analyzed. It is a critical step in the scanning workflow where the scanner inspects the volume's contents for security risks without modifying the original data. |
| `ec2:CreateVolume` | Volumes with the request tag: `managed_by: paloaltonetworks` tag | `gcp_saas_role` | Create an EBS volume. This permission is used to create a temporary volume from a snapshot for analysis. It enables the scanner to inspect data in an isolated environment without impacting the performance or integrity of the live production workload. |
| `ec2:DeleteVolume` | Volumes in the specified account with the request tag: `managed_by: paloaltonetworks` | `gcp_saas_role` | Delete an EBS volume. This permission is used to remove the temporary volumes created for analysis after the scan is finished. It ensures that no data artifacts remain in the environment, maintaining security and reducing storage costs. |
| `ec2:DescribeVolumeAttribute` | Volumes in the specified account with the request tag: `managed_by: paloaltonetworks` | `gcp_saas_role` | View volume attributes. This allows Cortex to check specific properties of EBS volumes, such as encryption status or IOPS, to ensure compatibility and correct configuration before attaching them to a scanner. |
| `ec2:DescribeVolumes` | `*` | `gcp_saas_role` | List EBS volumes. This permission provides an inventory of volumes in the account, which is necessary to identify the volumes that need to be scanned or to verify the status of temporary volumes created during the process. |
| `ec2:DescribeVolumesModifications` | `*` | `gcp_saas_role` | View volume modification status. This allows Cortex to track the progress of volume operations, ensuring that volumes are in a stable state before they are attached to scanners or deleted. |
| `ec2:DescribeVolumeStatus` | `*` | `gcp_saas_role` | View volume status. This permission is used to verify the health and availability of EBS volumes, ensuring that data can be reliably accessed during the scanning process. |
| `ec2:DetachVolume` | Volumes in the specified account with the request tag: `managed_by: paloaltonetworks` | `gcp_saas_role` | Detach a volume from an instance. This permission is used to disconnect the temporary analysis volume from the scanner VM once the scan is complete, enabling the subsequent deletion of the volume. |
| `ec2:ImportVolume` | Volumes in the specified account with the request tag: `managed_by: paloaltonetworks` | `gcp_saas_role` | Import a volume. This permission enables the creation of a volume from an external source or file, supporting specific migration or recovery scanning workflows where data needs to be brought into the environment for analysis. |
| `ec2:ModifyVolume` | `*` Volumes in the specified account with the request tag: `managed_by: paloaltonetworks` | `gcp_saas_role` | Modify volume attributes. This permission allows Cortex to adjust volume settings if necessary, such as performance parameters, to optimize the scanning process. |
