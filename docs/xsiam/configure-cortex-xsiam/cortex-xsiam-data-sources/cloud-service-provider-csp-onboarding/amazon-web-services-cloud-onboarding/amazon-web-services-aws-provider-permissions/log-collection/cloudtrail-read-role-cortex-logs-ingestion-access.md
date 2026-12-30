# CloudTrail Read Role (cortex-logs-ingestion-access)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Log Collection permissions > CloudTrail Read Role (cortex-logs-ingestion-access)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/cloudtrail-read-role-cortex-logs-ingestion-access
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the CloudTrail Read Role (cortex-logs-ingestion-access) in the Log Collection capability.

The customer-side IAM Role that Cortex XSIAM assumes to read CloudTrail log objects.

The attached `CloudTrailReadAccessPolicy` is scoped exclusively to Cortex XSIAM-created resources, with no access to any other S3 bucket, SQS queue, or KMS key in the customer's account.

|  |  |
| --- | --- |
| Created when | Audit Logs enabled with Automatic collection mode |
| Trust | `sts:AssumeRoleWithWebIdentity` from a Cortex XSIAM-controlled identity federated through Google's OIDC provider, gated by `accounts.google.com:oaud` and `accounts.google.com:sub` conditions |
| Attached policy | `CloudTrailReadAccessPolicy` |
| Assignment scope | Deployment account only |
