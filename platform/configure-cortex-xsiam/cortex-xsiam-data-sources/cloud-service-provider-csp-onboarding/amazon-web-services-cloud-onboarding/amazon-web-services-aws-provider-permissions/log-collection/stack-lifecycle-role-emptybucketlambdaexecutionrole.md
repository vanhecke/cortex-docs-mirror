# Stack Lifecycle Role (EmptyBucketLambdaExecutionRole)
> Review the Amazon Web Services (AWS) permissions that Cortex requests for the Stack Lifecycle Role (EmptyBucketLambdaExecutionRole) in the Log Collection capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole, data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/log-collection/stack-lifecycle-role-emptybucketlambdaexecutionrole

An in-account IAM role used exclusively by an AWS Lambda custom resource that the Cortex onboarding CloudFormation template provisions to support stack lifecycle operations. Specifically, it empties a Cortex-provisioned S3 bucket of all objects, object versions, and delete markers so that CloudFormation can delete the bucket during stack teardown.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**This role is not accessible to Cortex.** Cortex has no trust relationship to it and cannot assume, invoke, or otherwise use it. It is invoked only by the AWS Lambda service inside the customer's own AWS account.

[/only]

[only DSPM]

**Note:**
**Note:** This role is not accessible to Cortex Data Security. Cortex Data Security has no trust relationship to it and cannot assume, invoke, or otherwise use it. It is invoked only by the AWS Lambda service inside the customer's own AWS account.

[/only]

Created when: Created automatically by any Cortex onboarding template that provisions an S3 bucket which must be emptied before deletion. For example: DSPM scan-results buckets, log/CloudTrail buckets, or Automation artifact buckets.
Lifecycle: Bound 1:1 to the parent CloudFormation stack. The role is removed when the stack is deleted.
Trust: `sts:AssumeRole` from the AWS Lambda service principal (`lambda.amazonaws.com`) only. No Cortex principal is listed in the trust policy and no `sts:ExternalId` condition is present, because no external party, including Cortex, is ever permitted to assume this role.
