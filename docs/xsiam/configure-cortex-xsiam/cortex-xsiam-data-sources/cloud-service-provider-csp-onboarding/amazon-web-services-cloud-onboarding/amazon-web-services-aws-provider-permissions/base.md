# Base permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Base permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/base
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) Base permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

Base (and Discovery) permissions represent the foundational, mandatory role assignments required to successfully onboard your AWS environment to Cortex XSIAM.

Deployed at every onboarding scope. Provides core asset discovery and CSPM scanning.

The following table lists the roles and policies that Cortex XSIAM uses for Base:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Cortex XSIAM Platform Role (CortexPlatformRole)](base/cortex-xsiam-platform-role-cortexplatformrole.md) | The primary customer-side IAM Role that Cortex XSIAM assumes to perform read-only asset discovery and CSPM scanning. | Mandatory for onboarding scopes. |
| [Onboarding Lambda Execution Role (CortexTemplateCustomLambdaExecutionRole)](base/onboarding-lambda-execution-role-cortextemplatecustomlambdaexecutionrole.md) | Used only during stack creation, a short-lived service role by the onboarding registration Lambda. | Mandatory. All onboarding scopes. Lambda runs once on stack CREATE |
