# Data Security Posture Management (DSPM) permissions
> Review the Amazon Web Services (AWS) Data Security Posture Management (DSPM) permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm

Conditional (opt-in). Discovers, classifies, and assesses customer data assets across S3, RDS, DynamoDB, Redshift, and EBS. Unlike CSPM, DSPM reads actual customer data content (object samples and database rows) for sensitive-data classification.

The following table lists the roles and policies that Cortex uses for Data Security Posture Management (DSPM):

| Role or policy | Description | Created when |
|---|---|---|
| [DSPM Policy (Cortex-DSPM-Policy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-policy.md) | A customer-managed policy that DSPM attaches to the Base capability's `CortexPlatformRole`. | DSPM capability enabled |
| [DSPM Policy (Cortex-DSPM-Scanner-Policy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm/dspm-policy-cortex-dspm-scanner-policy.md) | A customer-managed policy that DSPM attaches to the shared `CortexPlatformScannerRole`. | DSPM capability enabled |
