# Automatic subscription deployment (Azure Policy) permissions
> Cortex requires these Microsoft Azure roles only for tenant or management group onboarding with ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation enabled.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base

When you onboard a tenant or management group, Cortex uses Azure Policy to deploy the resources that some capabilities need in each subscription. This includes subscriptions that you add to the scope later.

Cortex sets up automatic subscription deployment only when you enable at least one of Agentless Disk Scanning (ADS), Data Security Posture Management (DSPM), Kubernetes Security, or Secret Security Posture and Correlation.

Cortex doesn't use automatic subscription deployment for subscription onboarding or Entra ID-only onboarding.

For details about how automatic subscription deployment works, see Automated deployment per subscription with Azure policy.

The following table lists the roles and policies that Cortex uses for automatic subscription deployment:

| Role or policy | Description | Created when |
|---|---|---|
| [Onboarding Managed Identity Role (cortex-mi-role-{suffix})](base/onboarding-managed-identity-role-cortex-mi-role-suffix.md) | This custom Azure RBAC role contains the permissions needed to deploy Cortex per-subscription deployment artifacts. | Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding. |
| [Policy Remediation Role (cortex-policy-{suffix})](base/policy-remediation-role-cortex-policy-suffix.md) | This custom Azure RBAC role has the minimal permissions needed for the Cortex Service Principal to trigger Azure Policy remediation tasks. | Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding. |
