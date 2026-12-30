# Policy Remediation Role (cortex-policy-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Automatic subscription deployment (Azure Policy) permissions > Policy Remediation Role (cortex-policy-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Policy Remediation Role (cortex-policy-{suffix}) in automatic subscription deployment (Azure Policy).

This custom Azure RBAC role has the minimal permissions needed for the Cortex XSIAM Service Principal to trigger Azure Policy remediation tasks. The service principal cannot modify the policy definition or the embedded Azure Resource Manager (ARM) template; it can only request that Azure Policy re-evaluate compliance and run the existing remediation.

|  |  |
| --- | --- |
| Created when | Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding. |
| Assigned to | Cortex XSIAM Service Principal. |
| Assignment scope | Management Group (Tenant Root Management Group for Tenant onboarding). |
| Used by | Cortex XSIAM to trigger periodic Azure Policy remediation. The remediation causes the onboarding UAMI to deploy Cortex XSIAM resources into any subscription where the Cortex XSIAM resource group is missing or out of date. This happens, for example, when you add a subscription, after a Cortex XSIAM template upgrade, or when a previous deployment didn't complete. |

**`cortex-policy-{suffix}`: permissions**

| Permission | Description |
| --- | --- |
| Microsoft.PolicyInsights/remediations/read | Retrieve Azure Policy remediation task details. Cortex XSIAM uses this permission to monitor policy remediation status during onboarding deployments. |
| Microsoft.PolicyInsights/remediations/write | Create or update Azure Policy remediation tasks for Cortex XSIAM onboarding. Cortex XSIAM uses this permission to trigger policy-based remediation that deploys onboarding resources to subscriptions. |
