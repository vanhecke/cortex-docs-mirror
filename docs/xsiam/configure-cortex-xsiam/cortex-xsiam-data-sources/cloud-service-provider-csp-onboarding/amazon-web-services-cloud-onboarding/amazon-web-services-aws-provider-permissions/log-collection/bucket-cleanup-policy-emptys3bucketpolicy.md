# Bucket Cleanup Policy (EmptyS3BucketPolicy)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Log Collection permissions > Bucket Cleanup Policy (EmptyS3BucketPolicy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/bucket-cleanup-policy-emptys3bucketpolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/bucket-cleanup-policy-emptys3bucketpolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/bucket-cleanup-policy-emptys3bucketpolicy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/bucket-cleanup-policy-emptys3bucketpolicy
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/bucket-cleanup-policy-emptys3bucketpolicy
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the Bucket Cleanup Policy (EmptyS3BucketPolicy) in the Log Collection capability.

**Attached to `EmptyBucketLambdaExecutionRole`**

A customer-managed policy that grants the cleanup Lambda the S3 list/delete permissions needed to empty the CloudTrail logs bucket on stack deletion.

|  |  |
| --- | --- |
| Created when | Audit Logs enabled. |
| Attached to | `EmptyBucketLambdaExecutionRole` |
| Resource scoping | Cortex XSIAM-created CloudTrail logs S3 bucket only. |
| Lifecycle | Exercised only on stack deletion. |

**`EmptyS3BucketPolicy` permissions:**

| Permission | Purpose | Scope |
| --- | --- | --- |
| s3:DeleteObject | Delete an object from an S3 bucket. Cortex XSIAM uses this permission to remove temporary scan artifacts after scanning and processing is complete. | The Cortex XSIAM-created CloudTrail logs bucket only: `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>` and `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>/*` |
| s3:DeleteObjectVersion | Delete a specific, version-controlled instance of an object from an S3 bucket. Cortex XSIAM uses this permission to permanently remove older or duplicated versions of temporary scan artifacts, preventing unnecessary storage costs and ensuring the S3 bucket is completely emptied upon stack deletion. | The Cortex XSIAM-created CloudTrail logs bucket only: `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>` and `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>/*` |
| s3:ListBucket | List the contents of the CloudTrail logs S3 bucket. Cortex XSIAM uses this to discover available log files for ingestion, enabling continuous and complete security monitoring of AWS environments. | The Cortex XSIAM-created CloudTrail logs bucket only: `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>` and `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>/*` |
