# DSPM Policy (Cortex-DSPM-Scanner-Policy)
> Review the Amazon Web Services (AWS) permissions that Cortex requests for the DSPM Policy (Cortex-DSPM-Scanner-Policy) in the Data Security Posture Management (DSPM) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-scanner-policy, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-scanner-policy, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-scanner-policy, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-scanner-policy, data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-scanner-policy

A customer-managed policy that DSPM attaches to the shared `CortexPlatformScannerRole`. This is the role that actually reads customer data content for sensitive-data classification (the discovery/orchestration policy above runs on `CortexPlatformRole`).

**Attached to `CortexPlatformScannerRole`**

Created when: DSPM capability enabled
Attached to: `CortexPlatformScannerRole`
Function: Reads customer data content (object samples / database rows) for sensitive-data classification.

**`Cortex-DSPM-Scanner-Policy` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| cloudwatch:GetMetricStatistics | Read AWS service usage metrics. Cortex uses this to pace scan throughput and avoid impacting customer workloads. | `*` |
| dynamodb:DescribeTable | Read DynamoDB table schema and configuration. Cortex uses this to characterize the table as a data asset prior to sampling. | `dynamodb:*:${AWS::AccountId}:table/*` |
| dynamodb:Scan | Sample rows from DynamoDB tables. Cortex uses this for sensitive-data classification. | `dynamodb:*:${AWS::AccountId}:table/*` |
| iam:PassRole | Pass the scanner role to AWS services that act on the scanner's behalf during scan orchestration. Restricted to roles whose name begins with CortexPlatformScannerRole in the same account. | `iam::${AWS::AccountId}:role/${CortexPlatformScannerRoleName}*` |
| kms:Decrypt | Decrypt KMS-encrypted customer data and exported snapshot payloads. Cortex uses this so that DSPM can analyze plaintext content for sensitive-data classification. | `*` |
| kms:DescribeKey | Read KMS key metadata. Cortex uses this to perform cryptographic operations against encrypted customer data and against Cortex-managed keys. | Customer keys — `*` (no condition), paired with `kms:Decrypt`Cortex-managed key — `kms:*:${MTKmsAccountDSPM}:key/*` (no condition), paired with `kms:GenerateDataKeyWithoutPlaintext` |
| kms:GenerateDataKeyWithoutPlaintext | Obtain an encrypted data key from the Cortex-managed KMS key. Cortex uses this for envelope-encryption operations performed during DSPM scanning. Scoped to the Cortex-managed KMS account only; the plaintext key is never returned to the scanner. | `kms:*:${MTKmsAccountDSPM}:key/*` |
| s3:GetBucketLocation | Resolve the AWS region of the Cortex artifact bucket. Cortex uses this so that the scanner connects to the correct regional S3 endpoint. | `s3:::cortex-artifact*``s3:::cortex-artifact*/*` |
| s3:GetObject | Retrieve S3 object contents. Cortex uses this for both customer data samples for classification and DSPM-exported snapshot data staged in Cortex artifact buckets. | Cortex-managed DSPM artifact buckets — `s3:::cortex-artifact*`, `s3:::cortex-artifact*/*`Customer-data classification reads — `*` (account-wide) |
| s3:GetObjectAttributes | Retrieve object metadata such as size, checksum, and storage class. Cortex uses this to inspect objects in Cortex artifact buckets prior to retrieval. | `s3:::cortex-artifact*``s3:::cortex-artifact*/*` |
| s3:ListBucket | List the contents of an S3 bucket. Cortex uses this to discover customer objects eligible for sensitive-data classification and to locate exported DSPM artifacts. | Cortex-managed DSPM artifact buckets — `s3:::cortex-artifact*`, `s3:::cortex-artifact*/*`Customer-data classification enumeration — `*` (account-wide) |
