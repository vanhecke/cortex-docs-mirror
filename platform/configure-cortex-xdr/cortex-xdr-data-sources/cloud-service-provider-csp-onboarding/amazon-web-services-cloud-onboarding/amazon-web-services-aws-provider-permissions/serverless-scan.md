# Serverless Scan permissions
> Review the Amazon Web Services (AWS) Serverless Scan permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan

Conditional (opt-in). Lets Cortex XDR read AWS Lambda function code, configuration, and layer versions for security scanning. Read-only: no invoke, update, or delete.

The following table lists the roles and policies that Cortex XDR uses for Serverless Scan:

| Role or policy | Description | Created when |
|---|---|---|
| [Serverless Scanning Policy (LAMBDAAccessPolicy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/serverless-scan/serverless-scanning-policy-lambdaaccesspolicy.md) | A customer-managed policy that Serverless Scanning attaches to the shared `CortexPlatformScannerRole`. | Serverless Scanning capability enabled. |
