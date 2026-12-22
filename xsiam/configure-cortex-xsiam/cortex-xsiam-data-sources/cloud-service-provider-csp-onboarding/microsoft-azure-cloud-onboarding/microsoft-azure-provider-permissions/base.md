---
description: >-
  Review the Microsoft Azure Base permissions that Cortex XSIAM requests during
  cloud onboarding, organized by role and policy.
tags:
  - cortex-xsiam
---

# Base permissions

Base (and Discovery) permissions represent the foundational, mandatory role assignments required to successfully onboard your Azure environment to Cortex XSIAM.

The following table lists the roles and policies that Cortex XSIAM uses for Base:

| Role or policy                                                                                                            | Description                                                                                                                                      | Created when                           |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------- |
| [Onboarding Managed Identity Role (cortex-mi-role-{suffix})](base/onboarding-managed-identity-role-cortex-mi-role-suffix) | This custom Azure RBAC role contains the permissions needed to deploy Cortex XSIAM per-subscription deployment artifacts.                        | Management Group or Tenant scope only  |
| [Policy Remediation Role (cortex-policy-{suffix})](base/policy-remediation-role-cortex-policy-suffix)                     | This custom Azure RBAC role has the minimal permissions needed for the Cortex XSIAM Service Principal to trigger Azure Policy remediation tasks. | Management Group or Tenant scope only. |
