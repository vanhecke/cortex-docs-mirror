# Onboarding Lambda Execution Role (CortexTemplateCustomLambdaExecutionRole)
> Review the Amazon Web Services (AWS) permissions that Cortex requests for the Onboarding Lambda Execution Role (CortexTemplateCustomLambdaExecutionRole) in the Base capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole, data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole

Used only during stack creation, a short-lived service role by the onboarding registration Lambda.

Created when: Mandatory. All onboarding scopes. Lambda runs once on stack CREATE
Trust: Service: `lambda.amazonaws.com` (`sts:AssumeRole`)
Inline statements: None
AWS-managed policies: AWS-managed `service-role/AWSLambdaBasicExecutionRole` (CloudWatch Logs write).At Organization scope only, also `AWS-managed AWSOrganizationsReadOnlyAccess`. The Lambda calls `organizations:DescribeOrganization` once on stack CREATE to read the customer's AWS Organizations metadata (management-account ID, root ID, feature set) so the StackSet can be configured to fan out the Cortex roles to the correct member accounts.
Lifecycle: Short-lived; used only during stack creation
Assignment scope: Deployment account only
