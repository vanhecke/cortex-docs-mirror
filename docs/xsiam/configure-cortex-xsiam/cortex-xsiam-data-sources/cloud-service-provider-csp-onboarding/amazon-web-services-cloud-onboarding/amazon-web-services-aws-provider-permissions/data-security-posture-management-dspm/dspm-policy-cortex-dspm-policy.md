# DSPM Policy (Cortex-DSPM-Policy)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Data Security Posture Management (DSPM) permissions > DSPM Policy (Cortex-DSPM-Policy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-policy
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-policy
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the DSPM Policy (Cortex-DSPM-Policy) in the Data Security Posture Management (DSPM) capability.

A customer-managed policy that DSPM attaches to the Base capability's `CortexPlatformRole`. Grants the lifecycle and read permissions DSPM needs to discover sensitive data, orchestrate snapshot exports, and prepare data for the scanner role to actually read.

**Attached to `CortexPlatformRole`**

|  |  |
| --- | --- |
| Created when | DSPM capability enabled |
| Attached to | `CortexPlatformRole` |
| Tag scoping | Destructive RDS / Redshift snapshot deletes scoped to tag `managed_by=paloaltonetworks` (Cortex XSIAM-owned snapshots only). |
| Resource scoping | S3 `read = *` because DSPM discovers sensitive data in arbitrary buckets; S3 write/delete limited to the `Cortex-internal cortex-artifact*` buckets. |

**`Cortex-DSPM-Policy` permissions:**

| Permission | Purpose | Scope |
| --- | --- | --- |
| cloudwatch:GetMetricStatistics | Read service usage metrics from CloudWatch. Cortex XSIAM uses this to size DSPM scan operations and monitor resource consumption. | `*` (no condition) |
| dynamodb:DescribeTable | Read DynamoDB table schemas and configurations. Cortex XSIAM uses this to discover and assess DynamoDB tables as data assets. | `dynamodb:*:${AWS::AccountId}:table/*` (no condition) |
| iam:PassRole | Pass the CortexPlatformRole to the RDS service so that RDS can write exported snapshot data to the Cortex XSIAM S3 bucket on behalf of Cortex XSIAM. Restricted to rds.amazonaws.com. | `iam::${AWS::AccountId}:role/${CortexPlatformRoleName}*` where `iam:PassedToService = rds.amazonaws.com` |
| kms:CreateGrant | Create KMS grants that authorize the RDS export service to use customer or Cortex XSIAM KMS keys when writing encrypted snapshot data to S3. Grant scoped to AWS resources only. | `kms:*:*:key/*` where `Bool kms:GrantIsForAWSResource = true` |
| kms:DescribeKey | Read Cortex XSIAM-managed KMS key metadata. Cortex XSIAM uses this to perform encrypted snapshot export and re-encryption. | `kms:*:${MTKmsAccountDSPM}:key/*` (no condition) |
| kms:GenerateDataKeyWithoutPlaintext | Generate envelope-encryption data keys without exposing plaintext. Cortex XSIAM uses this to protect exported snapshot data. | `kms:*:${MTKmsAccountDSPM}:key/*` (no condition) |
| rds:AddTagsToResource | Add tags to RDS resources. Cortex XSIAM uses this to tag Cortex XSIAM-created snapshots with the `managed_by=paloaltonetworks` tag, enabling safe lifecycle management and cleanup. | `*` (no condition) |
| rds:CreateDBClusterSnapshot | Create a point-in-time snapshot of an RDS cluster. Cortex XSIAM uses this to capture cluster state for scanning. | `*` (no condition) |
| rds:CreateDBSnapshot | Create a point-in-time snapshot of an RDS instance. Cortex XSIAM uses this to capture instance state so that DSPM can scan it without impacting production. | `*` (no condition) |
| rds:DeleteDBClusterSnapshot | Delete RDS cluster snapshots. Cortex XSIAM uses this to clean up Cortex XSIAM-created cluster snapshots after scanning, minimizing storage cost. Restricted to resources with the `managed_by=paloaltonetworks` tag. | `*` where `aws:ResourceTag/managed_by = paloaltonetworks` |
| rds:DeleteDBSnapshot | Delete RDS database snapshots. Cortex XSIAM uses this to clean up Cortex XSIAM-created instance snapshots after scanning, minimizing storage cost. Restricted to resources carrying the `managed_by=paloaltonetworks` tag. | `*` where `aws:ResourceTag/managed_by = paloaltonetworks` |
| rds:DescribeDBClusters | List RDS database clusters in the account. Cortex XSIAM uses this to discover database clusters as scan targets. | `*` (no condition) |
| rds:DescribeDBClusterSnapshots | List existing RDS cluster snapshots. Cortex XSIAM uses this to identify candidates for export and scanning. | `*` (no condition) |
| rds:DescribeDBInstances | List RDS database instances in the account. Cortex XSIAM uses this to identify data assets eligible for sensitive-data classification. | `*` (no condition) |
| rds:DescribeDBSnapshots | List existing RDS instance snapshots. Cortex XSIAM uses this to identify candidates for export and scanning. | `*` (no condition) |
| rds:DescribeExportTasks | List RDS export tasks in the account. Cortex XSIAM uses this to monitor snapshot export progress and determine when data is ready for scanning. | `*` (no condition) |
| rds:StartExportTask | Start an RDS export task. Cortex XSIAM uses this to export RDS snapshot data to the Cortex XSIAM S3 artifact bucket where DSPM scanners can read it. | `*` (no condition) |
| redshift:CreateClusterSnapshot | Create a snapshot of a Redshift cluster. Cortex XSIAM uses this to capture cluster state for sensitive-data classification without impacting production. | `*` (no condition) |
| redshift:CreateTags | Add tags to Redshift resources. Cortex XSIAM uses this to tag Cortex XSIAM-created Redshift snapshots for tracking and automated cleanup. | `*` (no condition) |
| redshift:DeleteClusterSnapshot | Delete Redshift cluster snapshots. Cortex XSIAM uses this to clean up Cortex XSIAM-created Redshift snapshots after scanning. Restricted to resources carrying the `managed_by=paloaltonetworks` tag. | `*` where `aws:ResourceTag/managed_by = paloaltonetworks` |
| redshift:DescribeClusters | List Redshift clusters in the account. Cortex XSIAM uses this to discover data warehouses as scan targets. | `*` (no condition) |
| redshift:DescribeClusterSnapshots | List existing Redshift cluster snapshots. Cortex XSIAM uses this to identify snapshots available for scanning. | `*` (no condition) |
| redshift-serverless:DeleteResourcePolicy | Delete resource policies from Redshift Serverless resources. Cortex XSIAM uses this to revoke temporary scan access after scanning completes. Restricted to resources carrying the `managed_by=paloaltonetworks` tag. | `*` where `aws:ResourceTag/managed_by = paloaltonetworks` |
| redshift-serverless:GetResourcePolicy | Read resource policies from Redshift Serverless resources. Cortex XSIAM uses this to review existing policies before granting temporary scan access. | `*` where `aws:ResourceTag/managed_by = paloaltonetworks` |
| redshift-serverless:PutResourcePolicy | Set resource policies on Redshift Serverless resources. Cortex XSIAM uses this to establish temporary access to Redshift Serverless namespaces so that DSPM scanners can read data. | `*` where `aws:ResourceTag/managed_by = paloaltonetworks` |
| s3:DeleteObject | Delete an object from an S3 bucket. Cortex XSIAM uses this to remove temporary scan artifacts from Cortex XSIAM-managed cortex-artifact\* buckets after processing. | `s3:::cortex-artifact*`, `s3:::cortex-artifact*/*` (no condition) |
| s3:GetBucketLocation | Retrieve the region of an S3 bucket. Cortex XSIAM uses this to resolve the region of the Cortex XSIAM artifact bucket for cross-region data transfer operations. | `s3:::cortex-artifact*`, `s3:::cortex-artifact*/*` (no condition) |
| s3:GetObject | Download objects from an S3 bucket. Cortex XSIAM uses this to retrieve S3 object samples for sensitive-data classification and to read DSPM artifacts from Cortex XSIAM buckets. | `s3:::cortex-artifact*`, `s3:::cortex-artifact*/*` (no condition)`s3:::*` (no condition) |
| s3:GetObjectAcl | Retrieve the access control list (ACL) of an S3 object. Cortex XSIAM uses this to inspect per-object access controls and assess S3 data exposure risk. | `s3:::*` (no condition) |
| s3:ListBucket | List the contents of an S3 bucket. Cortex XSIAM uses this to enumerate objects in customer S3 buckets and identify sensitive-data scan targets. | `s3:::cortex-artifact*`, `s3:::cortex-artifact*/*` (no condition)`s3:::*` (no condition) |
| s3:PutObject | Upload objects to an S3 bucket. Cortex XSIAM uses this to write scan artifacts and intermediate data into the Cortex XSIAM-managed cortex-artifact\* S3 buckets. | `s3:::cortex-artifact*`, `s3:::cortex-artifact*/*` (no condition) |
