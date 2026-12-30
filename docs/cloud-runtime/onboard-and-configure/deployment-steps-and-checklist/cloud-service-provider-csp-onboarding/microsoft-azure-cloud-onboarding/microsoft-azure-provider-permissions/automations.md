# Automations permissions

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Automations permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/automations
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Microsoft Azure Automations permissions that Cortex Cloud requests during cloud onboarding, organized by role and policy.
Conditional (opt-in). Allows Cortex Cloud to automatically remediate misconfigurations on customer Azure resources by modifying networking, storage, compute, identity-protection, and database resource configurations.

The following table lists the roles and policies that Cortex Cloud uses for Automations:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Automation Role (automationRole-{suffix})](automations/automation-role-automationrole-suffix.md) | Custom Azure RBAC role that grants the Cortex Cloud Service Principal write and delete access on customer resources for automated remediation. | Automation capability enabled. |

## About automation permission scopes for unified Cortex platform cloud content packs

The unified Cortex platform cloud content packs (AWS, Azure, and GCP) require a defined set of automation permissions to enable full integration with your cloud environment. Review the following before configuring access:

* **Forward compatibility**: The permission set declared by each pack covers both currently available commands and commands planned for future releases. This eliminates the need to re-authorize permissions with each pack update.
* **Granular review**: To see the permissions required for a specific command, refer to the Command Details section in the pack documentation.
* **Custom scoping**: If your security policy requires permissions more restrictive than the recommended defaults, use a custom deployment template to define your access levels manually.

> **Warning:** Reducing permissions below the recommended level may cause specific commands to fail or limit functionality in future pack updates.
