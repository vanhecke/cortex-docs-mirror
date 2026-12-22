---
description: >-
  Review the Microsoft Azure permissions that Cortex XSIAM requests for the
  Policy Remediation Role (cortex-policy-{suffix}) in the Base capability.
tags:
  - cortex-xsiam
---

# Policy Remediation Role (cortex-policy-{suffix})

This custom Azure RBAC role has the minimal permissions needed for the Cortex XSIAM Service Principal to trigger Azure Policy remediation tasks. The service principal cannot modify the policy definition or the embedded Azure Resource Manager (ARM) template; it can only request that Azure Policy re-evaluate compliance and run the existing remediation.

|                  |                                                                                                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when     | Management Group or Tenant scope only.                                                                                                                                       |
| Assigned to      | Cortex XSIAM Service Principal.                                                                                                                                              |
| Assignment scope | Management Group (Tenant Root Management Group for Tenant onboarding).                                                                                                       |
| Used by          | Cortex XSIAM to trigger periodic Azure Policy remediation, which in turn causes the Onboarding UAMI to deploy Cortex XSIAM resources into any newly-discovered subscription. |

**`cortex-policy-{suffix}`: permissions**

| Permission                                  | Description                                                                                                                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Microsoft.PolicyInsights/remediations/read  | Retrieve Azure Policy remediation task details. Cortex XSIAM uses this permission to monitor policy remediation status during onboarding deployments.                                                  |
| Microsoft.PolicyInsights/remediations/write | Create or update Azure Policy remediation tasks for Cortex XSIAM onboarding. Cortex XSIAM uses this permission to trigger policy-based remediation that deploys onboarding resources to subscriptions. |
