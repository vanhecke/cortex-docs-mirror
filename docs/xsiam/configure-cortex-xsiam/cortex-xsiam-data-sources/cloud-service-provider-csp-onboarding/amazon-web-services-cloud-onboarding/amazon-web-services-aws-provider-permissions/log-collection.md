# Log Collection permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Log Collection permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) Log Collection permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

Conditional (opt-in). Routes AWS CloudTrail logs to a Cortex XSIAM-owned pipeline, read by Cortex XSIAM via OIDC federation.

The following table lists the roles and policies that Cortex XSIAM uses for Log Collection:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [CloudTrail Read Role (cortex-logs-ingestion-access)](log-collection/cloudtrail-read-role-cortex-logs-ingestion-access.md) | The customer-side IAM Role that Cortex XSIAM assumes to read CloudTrail log objects. | Audit Logs enabled with Automatic collection mode |
| [CloudTrail Read Policy (CloudTrailReadAccessPolicy)](log-collection/cloudtrail-read-policy-cloudtrailreadaccesspolicy.md) | A customer-managed policy that grants Cortex XSIAM read access to the CloudTrail logs S3 bucket, the SQS notification queue, and the KMS key used to encrypt them. | Audit Logs enabled with Automatic collection mode. |
| [Stack Lifecycle Role (EmptyBucketLambdaExecutionRole)](log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole.md) | An in-account IAM role used exclusively by an AWS Lambda custom resource that the Cortex XSIAM onboarding CloudFormation template provisions to support stack lifecycle operations. | Created automatically by any Cortex XSIAM onboarding template that provisions an S3 bucket which must be emptied before deletion. For example: DSPM scan-results buckets, log/CloudTrail buckets, or Automation artifact buckets. |
| [Bucket Cleanup Policy (EmptyS3BucketPolicy)](log-collection/bucket-cleanup-policy-emptys3bucketpolicy.md) | A customer-managed policy that grants the cleanup Lambda the S3 list/delete permissions needed to empty the CloudTrail logs bucket on stack deletion. | Audit Logs enabled. |
