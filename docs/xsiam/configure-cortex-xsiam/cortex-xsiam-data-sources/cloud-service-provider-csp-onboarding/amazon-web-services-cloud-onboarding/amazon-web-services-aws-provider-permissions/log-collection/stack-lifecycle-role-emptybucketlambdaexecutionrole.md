# Stack Lifecycle Role (EmptyBucketLambdaExecutionRole)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Log Collection permissions > Stack Lifecycle Role (EmptyBucketLambdaExecutionRole)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the Stack Lifecycle Role (EmptyBucketLambdaExecutionRole) in the Log Collection capability.

An in-account IAM role used exclusively by an AWS Lambda custom resource that the Cortex XSIAM onboarding CloudFormation template provisions to support stack lifecycle operations. Specifically, it empties a Cortex XSIAM-provisioned S3 bucket of all objects, object versions, and delete markers so that CloudFormation can delete the bucket during stack teardown.

**This role is not accessible to Cortex XSIAM.** Cortex XSIAM has no trust relationship to it and cannot assume, invoke, or otherwise use it. It is invoked only by the AWS Lambda service inside the customer's own AWS account.

|  |  |
| --- | --- |
| Created when | Created automatically by any Cortex XSIAM onboarding template that provisions an S3 bucket which must be emptied before deletion. For example: DSPM scan-results buckets, log/CloudTrail buckets, or Automation artifact buckets. |
| Lifecycle | Bound 1:1 to the parent CloudFormation stack. The role is removed when the stack is deleted. |
| Trust | `sts:AssumeRole` from the AWS Lambda service principal (`lambda.amazonaws.com`) only. No Cortex XSIAM principal is listed in the trust policy and no `sts:ExternalId` condition is present, because no external party, including Cortex XSIAM, is ever permitted to assume this role. |
