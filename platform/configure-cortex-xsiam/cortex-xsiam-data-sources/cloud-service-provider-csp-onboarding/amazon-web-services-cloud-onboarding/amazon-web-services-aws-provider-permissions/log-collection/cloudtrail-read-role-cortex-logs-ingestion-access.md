# CloudTrail Read Role (cortex-logs-ingestion-access)
> Review the Amazon Web Services (AWS) permissions that Cortex requests for the CloudTrail Read Role (cortex-logs-ingestion-access) in the Log Collection capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access, data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access

The customer-side IAM Role that Cortex assumes to read CloudTrail log objects.

The attached `CloudTrailReadAccessPolicy` is scoped exclusively to Cortex-created resources, with no access to any other S3 bucket, SQS queue, or KMS key in the customer's account.

Created when: Audit Logs enabled with Automatic collection mode
Trust: `sts:AssumeRoleWithWebIdentity` from a Cortex-controlled identity federated through Google's OIDC provider, gated by `accounts.google.com:oaud` and `accounts.google.com:sub` conditions
Attached policy: `CloudTrailReadAccessPolicy`
Assignment scope: Deployment account only
