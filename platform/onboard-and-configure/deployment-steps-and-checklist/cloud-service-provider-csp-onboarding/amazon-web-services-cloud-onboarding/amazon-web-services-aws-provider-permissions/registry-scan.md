# Registry Scan permissions
> Review the Amazon Web Services (AWS) Registry Scan permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan

Conditional (opt-in). Lets Cortex pull customer container images from Amazon ECR for security scanning.

The following table lists the roles and policies that Cortex uses for Registry Scan:

| Role or policy | Description | Created when |
|---|---|---|
| [Cortex Scanner Role (CortexPlatformScannerRole)](registry-scan/cortex-cloud-scanner-role-cortexplatformscannerrole.md) | A second customer-side IAM Role (distinct from `CortexPlatformRole`) created whenever any of Registry Scanning, DSPM, or Serverless Scanning is enabled. | Any of Registry Scanning, Serverless Scanning, or DSPM capabilities are enabled. |
| [Registry Scanning Policy (ECRAccessPolicy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/registry-scan/registry-scanning-policy-ecraccesspolicy.md) | A customer-managed policy that adds ECR pull access to the shared scanner role. | Registry scanning capability enabled. |
