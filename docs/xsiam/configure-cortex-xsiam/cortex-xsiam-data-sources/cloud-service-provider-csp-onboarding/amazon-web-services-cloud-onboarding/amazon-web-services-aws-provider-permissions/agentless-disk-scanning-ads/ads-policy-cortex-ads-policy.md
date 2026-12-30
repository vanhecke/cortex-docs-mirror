# ADS Policy (Cortex-ADS-Policy)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Agentless Disk Scanning (ADS) permissions > ADS Policy (Cortex-ADS-Policy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads/ads-policy-cortex-ads-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads/ads-policy-cortex-ads-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads/ads-policy-cortex-ads-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads/ads-policy-cortex-ads-policy
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads/ads-policy-cortex-ads-policy
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the ADS Policy (Cortex-ADS-Policy) in the Agentless Disk Scanning (ADS) capability.

**Attached to `CortexPlatformRole`**

A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`. ADS does not create a separate IAM Role.

|  |  |
| --- | --- |
| Created when | Agentless Disk Scanning capability enabled. |
| Attached to | `CortexPlatformRole` |
| Tag scoping | All write/delete actions scoped to tag managed_by=paloaltonetworks, so Cortex XSIAM can only modify snapshots and images Cortex XSIAM itself created. |
| Condition scoping | KMS grants scoped to `kms:ViaService = ec2.*.amazonaws.com`. |

**`Cortex-ADS-Policy` permissions:**

**ec2:CopyImage**
- Purpose: Copy encrypted Amazon Machine Images (AMIs) along with their associated snapshots for agentless disk scanning. The tagging condition ensures that any snapshots created during the copy operation are properly tagged, providing clear resource ownership and enabling automated cleanup after scanning completes.
- Scope: `ec2:*::image/*` (no condition)`ec2:*::snapshot/*` where `aws:RequestTag/managed_by = paloaltonetworks`

**ec2:CopySnapshot**
- Purpose: Create destination snapshots during the copy operation for agentless disk scanning. Cortex XSIAM uses this to complete the re-encryption process, ensuring all newly created snapshot copies are properly labeled for lifecycle management and automated cleanup after analysis.
- Scope: Source — `ec2:*::snapshot/snap-*` where `aws:ResourceTag/managed_by = paloaltonetworks`Destination — `ec2:*::snapshot/${*}` where `aws:RequestTag/managed_by = paloaltonetworks` (the `${*}` suffix is the `CopySnapshotSuffix` parameter default that constrains the destination snapshot's name pattern)

**ec2:CreateSnapshot**
- Purpose: Create new snapshots and tag them during the creation process for agentless disk scanning. Cortex XSIAM uses this to ensure all snapshots it creates are properly identified for tracking, cost visibility, and automated cleanup after scanning completes.
- Scope: Volume access — `ec2:*:*:volume/*` (no condition)Snapshot creation — `ec2:*::snapshot/*` where `aws:RequestTag/managed_by = paloaltonetworks`

**ec2:CreateSnapshots**
- Purpose: Create snapshots in batch and tag them during the creation process for agentless disk scanning. Cortex XSIAM uses this to ensure all batch-created snapshots are properly identified for tracking, cost visibility, and automated cleanup after scanning completes.
- Scope: Source resources — `ec2:*:*:instance/*` AND `ec2:*:*:volume/*` (no condition)Snapshot output — `ec2:*::snapshot/*` where `aws:RequestTag/managed_by = paloaltonetworks`

**ec2:CreateTags**
- Purpose: Apply tags to snapshots and images created by Cortex XSIAM during ADS scanning. Tagging is gated by the `ec2:CreateAction` condition so this permission can only tag resources that were just created by one of the listed actions in the same API call — it cannot be used to tag arbitrary existing resources.
- Scope: Snapshots — `ec2:*::snapshot/*` where `ec2:CreateAction ∈ [CreateSnapshot, CopySnapshot, CreateSnapshots, CopyImage]`Images — `ec2:*::image/*` where `ec2:CreateAction = CopyImage` AND `aws:RequestTag/managed_by = paloaltonetworks`

**ec2:DeleteSnapshot**
- Purpose: Delete temporary snapshots after agentless disk scanning completes. Cortex XSIAM removes snapshots it created during the scanning process to minimize storage costs and maintain a clean customer environment. Customer-owned snapshots are never affected.
- Scope: `ec2:*::snapshot/*` where `ec2:ResourceTag/managed_by = paloaltonetworks`

**ec2:DeregisterImage**
- Purpose: Deregister temporary AMI images created during the agentless disk scanning process. Cortex XSIAM removes these ephemeral re-encrypted images after scanning completes to prevent orphaned resources and unnecessary costs. Customer-owned images are never affected.
- Scope: `ec2:*::image/*` where `ec2:ResourceTag/managed_by = paloaltonetworks`

**ec2:DescribeImages**
- Purpose: Retrieve the status and metadata of EC2 images during agentless disk scanning operations. Cortex XSIAM uses this read-only permission to monitor image creation progress and verify that copied images are ready for scanning. No modifications are made to any customer resources.
- Scope: `*` (no condition)

**ec2:DescribeSnapshots**
- Purpose: Retrieve the status and metadata of EBS snapshots during agentless disk scanning operations. Cortex XSIAM uses this read-only permission to monitor snapshot creation progress and verify that snapshots are ready for scanning. No modifications are made to any customer resources.
- Scope: `*` (no condition)

**ec2:ModifySnapshotAttribute**
- Purpose: Share snapshots with the Palo Alto Networks outpost scanning account for agentless disk analysis. Cortex XSIAM modifies snapshot attributes to grant cross-account access so that the scanning infrastructure can analyze disk contents. Customer-owned snapshots are never shared.
- Scope: `ec2:*::snapshot/*` where `ec2:Add/userId = ${OutpostAccountId}` AND `ec2:ResourceTag/managed_by = paloaltonetworks`

**kms:CreateGrant**
- Purpose: Create KMS grants that authorize the EC2 service to perform the cryptographic operations required for cross-account agentless disk scanning. Two separate grants are issued: one against the source (customer) key to allow Decrypt and Encrypt for snapshot re-encryption, and one against the Cortex XSIAM ADS scanning key to allow Encrypt only on the destination.
- Scope: Source key grant (any account) — `kms:*:*:key/*` where `kms:ViaService LIKE ec2.*.amazonaws.com` AND `kms:GrantIsForAWSResource = true` AND `kms:GrantOperations ⊆ [Decrypt, Encrypt]`Cortex XSIAM ADS key grant (Cortex XSIAM account only) — `kms:*:${KmsAccountADS}:key/*` where `kms:ViaService LIKE ec2.*.amazonaws.com` AND `kms:GrantIsForAWSResource = true` AND `kms:GrantOperations ⊆ [Encrypt]`

**kms:DescribeKey**
- Purpose: Read KMS key metadata such as algorithm, state, and key usage on Cortex XSIAM-managed KMS keys in the Cortex XSIAM ADS scanning account. AWS requires this metadata before any cryptographic operation against those keys can be performed during agentless disk scanning. Restricted to keys in the Cortex XSIAM ADS KMS account, and only when the call is made via the EC2 service.
- Scope: `kms:*:${KmsAccountADS}:key/*` where `StringLike kms:ViaService = ec2.*.amazonaws.com`

**kms:GenerateDataKeyWithoutPlaintext**
- Purpose: Obtain an encrypted data key from the Cortex XSIAM-managed ADS KMS key for envelope encryption of EBS snapshots being re-encrypted into the Cortex XSIAM scanning account during cross-account agentless disk scanning. The plaintext form of the data key is never returned to Cortex XSIAM. Restricted to keys in the Cortex XSIAM ADS KMS account, and only when invoked via the EC2 service.
- Scope: `kms:*:${KmsAccountADS}:key/*` where `StringLike kms:ViaService = ec2.*.amazonaws.com`
