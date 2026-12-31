# Serverless Scan permissions
> Review the Amazon Web Services (AWS) Serverless Scan permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan

Conditional (opt-in). Lets Cortex read AWS Lambda function code, configuration, and layer versions for security scanning. Read-only: no invoke, update, or delete.

The following table lists the roles and policies that Cortex uses for Serverless Scan:

| Role or policy | Description | Created when |
|---|---|---|
| [Serverless Scanning Policy (LAMBDAAccessPolicy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan/serverless-scanning-policy-lambdaaccesspolicy.md) | A customer-managed policy that Serverless Scanning attaches to the shared `CortexPlatformScannerRole`. | Serverless Scanning capability enabled. |
