# Onboarding Lambda Execution Role (CortexTemplateCustomLambdaExecutionRole)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Base permissions > Onboarding Lambda Execution Role (CortexTemplateCustomLambdaExecutionRole)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the Onboarding Lambda Execution Role (CortexTemplateCustomLambdaExecutionRole) in the Base capability.

Used only during stack creation, a short-lived service role by the onboarding registration Lambda.

|  |  |
| --- | --- |
| Created when | Mandatory. All onboarding scopes. Lambda runs once on stack CREATE |
| Trust | Service: `lambda.amazonaws.com` (`sts:AssumeRole`) |
| Inline statements | None |
| AWS-managed policies | AWS-managed `service-role/AWSLambdaBasicExecutionRole` (CloudWatch Logs write).At Organization scope only, also `AWS-managed AWSOrganizationsReadOnlyAccess`. The Lambda calls `organizations:DescribeOrganization` once on stack CREATE to read the customer's AWS Organizations metadata (management-account ID, root ID, feature set) so the StackSet can be configured to fan out the Cortex XSIAM roles to the correct member accounts. |
| Lifecycle | Short-lived; used only during stack creation |
| Assignment scope | Deployment account only |
