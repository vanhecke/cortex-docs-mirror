# Log Collection permissions
> Review the Amazon Web Services (AWS) Log Collection permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection

Conditional (opt-in). Routes AWS CloudTrail logs to a Cortex XDR-owned pipeline, read by Cortex XDR via OIDC federation.

The following table lists the roles and policies that Cortex XDR uses for Log Collection:

| Role or policy | Description | Created when |
|---|---|---|
| [CloudTrail Read Role (cortex-logs-ingestion-access)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access.md) | The customer-side IAM Role that Cortex XDR assumes to read CloudTrail log objects. | Audit Logs enabled with Automatic collection mode |
| [CloudTrail Read Policy (CloudTrailReadAccessPolicy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-policy-cloudtrailreadaccesspolicy.md) | A customer-managed policy that grants Cortex XDR read access to the CloudTrail logs S3 bucket, the SQS notification queue, and the KMS key used to encrypt them. | Audit Logs enabled with Automatic collection mode. |
| [Stack Lifecycle Role (EmptyBucketLambdaExecutionRole)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole.md) | An in-account IAM role used exclusively by an AWS Lambda custom resource that the Cortex XDR onboarding CloudFormation template provisions to support stack lifecycle operations. | Created automatically by any Cortex XDR onboarding template that provisions an S3 bucket which must be emptied before deletion. For example: DSPM scan-results buckets, log/CloudTrail buckets, or Automation artifact buckets. |
| [Bucket Cleanup Policy (EmptyS3BucketPolicy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/bucket-cleanup-policy-emptys3bucketpolicy.md) | A customer-managed policy that grants the cleanup Lambda the S3 list/delete permissions needed to empty the CloudTrail logs bucket on stack deletion. | Audit Logs enabled. |
