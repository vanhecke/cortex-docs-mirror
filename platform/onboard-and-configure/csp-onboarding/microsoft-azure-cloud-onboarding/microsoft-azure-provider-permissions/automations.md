# Automations permissions
> Review the Microsoft Azure Automations permissions that Cortex Data Security requests during cloud onboarding, organized by role and policy.
Applies to: DSPM
src: data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/automations

Conditional (opt-in). Allows Cortex Data Security to automatically remediate misconfigurations on customer Azure resources by modifying networking, storage, compute, identity-protection, and database resource configurations.

The following table lists the roles and policies that Cortex Data Security uses for Automations:

| Role or policy | Description | Created when |
|---|---|---|
| [Automation Role (automationRole-{suffix})](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/automations/automation-role-automationrole-suffix.md) | Custom Azure RBAC role that grants the Cortex Data Security Service Principal write and delete access on customer resources for automated remediation. | Automation capability enabled. |

## About automation permission scopes for unified Cortex Data Security platform cloud content packs

The unified Cortex Data Security platform cloud content packs (AWS, Azure, and GCP) require a defined set of automation permissions to enable full integration with your cloud environment. Review the following before configuring access:

[shared B0031 B0032]
