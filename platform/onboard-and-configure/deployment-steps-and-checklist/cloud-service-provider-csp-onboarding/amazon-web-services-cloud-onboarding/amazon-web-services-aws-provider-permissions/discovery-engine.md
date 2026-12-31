# Discovery Engine permissions
> Review the Amazon Web Services (AWS) Discovery Engine permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine

The Discovery Engine permissions (and Base permissions) form the core of the visibility and asset inventory capabilities of Cortex. These permissions provide the foundational access necessary for continuous asset discovery and Cloud Security Posture Management (CSPM) scanning across your cloud estate.

The following table lists the roles and policies that Cortex uses for Discovery Engine:

| Role or policy | Description | Created when |
|---|---|---|
| [Discovery Policy (Cortex-DISCOVERY-Policy)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/discovery-engine/discovery-policy-cortex-discovery-policy.md) | A customer-managed policy that extends the Base capability's asset discovery coverage beyond what the AWS-managed `ReadOnlyAccess` and `SecurityAudit` policies cover. | Mandatory. Deployed alongside the Base capability. |
