# Policy Remediation Role (cortex-policy-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the Policy Remediation Role (cortex-policy-{suffix}) in automatic subscription deployment (Azure Policy).
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/policy-remediation-role-cortex-policy-suffix

This custom Azure RBAC role has the minimal permissions needed for the Cortex Service Principal to trigger Azure Policy remediation tasks. The service principal cannot modify the policy definition or the embedded Azure Resource Manager (ARM) template; it can only request that Azure Policy re-evaluate compliance and run the existing remediation.

Created when: Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding.
Assigned to: Cortex Service Principal.
Assignment scope: Management Group (Tenant Root Management Group for Tenant onboarding).
Used by: Cortex to trigger periodic Azure Policy remediation. The remediation causes the onboarding UAMI to deploy Cortex resources into any subscription where the Cortex resource group is missing or out of date. This happens, for example, when you add a subscription, after a Cortex template upgrade, or when a previous deployment didn't complete.

**`cortex-policy-{suffix}`: permissions**

| Permission | Description |
|---|---|
| Microsoft.PolicyInsights/remediations/read | Retrieve Azure Policy remediation task details. Cortex uses this permission to monitor policy remediation status during onboarding deployments. |
| Microsoft.PolicyInsights/remediations/write | Create or update Azure Policy remediation tasks for Cortex onboarding. Cortex uses this permission to trigger policy-based remediation that deploys onboarding resources to subscriptions. |
