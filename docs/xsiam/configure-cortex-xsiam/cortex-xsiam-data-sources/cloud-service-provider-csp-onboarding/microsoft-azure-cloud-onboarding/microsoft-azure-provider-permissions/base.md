# Automatic subscription deployment (Azure Policy) permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Automatic subscription deployment (Azure Policy) permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Cortex XSIAM requires these Microsoft Azure roles only for tenant or management group onboarding with ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation enabled.

When you onboard a tenant or management group, Cortex XSIAM uses Azure Policy to deploy the resources that some capabilities need in each subscription. This includes subscriptions that you add to the scope later.

Cortex XSIAM sets up automatic subscription deployment only when you enable at least one of Agentless Disk Scanning (ADS), Data Security Posture Management (DSPM), Kubernetes Security, or Secret Security Posture and Correlation.

Cortex XSIAM doesn't use automatic subscription deployment for subscription onboarding or Entra ID-only onboarding.

For details about how automatic subscription deployment works, see [Automated deployment per subscription with Azure policy](../onboard-microsoft-azure.md).

The following table lists the roles and policies that Cortex XSIAM uses for automatic subscription deployment:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Onboarding Managed Identity Role (cortex-mi-role-{suffix})](base/onboarding-managed-identity-role-cortex-mi-role-suffix.md) | This custom Azure RBAC role contains the permissions needed to deploy Cortex XSIAM per-subscription deployment artifacts. | Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding. |
| [Policy Remediation Role (cortex-policy-{suffix})](base/policy-remediation-role-cortex-policy-suffix.md) | This custom Azure RBAC role has the minimal permissions needed for the Cortex XSIAM Service Principal to trigger Azure Policy remediation tasks. | Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding. |
