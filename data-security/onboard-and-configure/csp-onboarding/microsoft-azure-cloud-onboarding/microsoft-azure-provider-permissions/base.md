---
description: >-
  Cortex Data Security requires these Microsoft Azure roles only for tenant or
  management group onboarding with ADS, DSPM, Kubernetes Security, or Secret
  Security Posture and Correlation enabled.
tags:
  - cortex-data-security
---

# Automatic subscription deployment (Azure Policy) permissions

When you onboard a tenant or management group, Cortex Data Security uses Azure Policy to deploy the resources that some capabilities need in each subscription. This includes subscriptions that you add to the scope later.

Cortex Data Security sets up automatic subscription deployment only when you enable at least one of Agentless Disk Scanning (ADS), Data Security Posture Management (DSPM), Kubernetes Security, or Secret Security Posture and Correlation.

Cortex Data Security doesn't use automatic subscription deployment for subscription onboarding or Entra ID-only onboarding.

For details about how automatic subscription deployment works, see [Automated deployment per subscription with Azure policy](../../onboard-microsoft-azure#automated-deployment-per-subscription-with-azure-policy).

The following table lists the roles and policies that Cortex Data Security uses for automatic subscription deployment:

| Role or policy                                                                                                            | Description                                                                                                                                              | Created when                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Onboarding Managed Identity Role (cortex-mi-role-{suffix})](base/onboarding-managed-identity-role-cortex-mi-role-suffix) | This custom Azure RBAC role contains the permissions needed to deploy Cortex Data Security per-subscription deployment artifacts.                        | Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding. |
| [Policy Remediation Role (cortex-policy-{suffix})](base/policy-remediation-role-cortex-policy-suffix)                     | This custom Azure RBAC role has the minimal permissions needed for the Cortex Data Security Service Principal to trigger Azure Policy remediation tasks. | Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding. |
