---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud requests for the
  Policy Remediation Role (cortex-policy-{suffix}) in automatic subscription
  deployment (Azure Policy).
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Policy Remediation Role (cortex-policy-{suffix})

This custom Azure RBAC role has the minimal permissions needed for the Cortex Cloud Service Principal to trigger Azure Policy remediation tasks. The service principal cannot modify the policy definition or the embedded Azure Resource Manager (ARM) template; it can only request that Azure Policy re-evaluate compliance and run the existing remediation.

|                  |                                                                                                                                                                                                                                                                                                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when     | Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding.                                                                                                                                                                                     |
| Assigned to      | Cortex Cloud Service Principal.                                                                                                                                                                                                                                                                                                                                             |
| Assignment scope | Management Group (Tenant Root Management Group for Tenant onboarding).                                                                                                                                                                                                                                                                                                      |
| Used by          | Cortex Cloud to trigger periodic Azure Policy remediation. The remediation causes the onboarding UAMI to deploy Cortex Cloud resources into any subscription where the Cortex Cloud resource group is missing or out of date. This happens, for example, when you add a subscription, after a Cortex Cloud template upgrade, or when a previous deployment didn't complete. |

**`cortex-policy-{suffix}`: permissions**

| Permission                                  | Description                                                                                                                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Microsoft.PolicyInsights/remediations/read  | Retrieve Azure Policy remediation task details. Cortex Cloud uses this permission to monitor policy remediation status during onboarding deployments.                                                  |
| Microsoft.PolicyInsights/remediations/write | Create or update Azure Policy remediation tasks for Cortex Cloud onboarding. Cortex Cloud uses this permission to trigger policy-based remediation that deploys onboarding resources to subscriptions. |
