---
description: >-
  Review the Microsoft Azure Automations permissions that Cortex Data Security
  requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-data-security
---

# Automations permissions

Conditional (opt-in). Allows Cortex Data Security to automatically remediate misconfigurations on customer Azure resources by modifying networking, storage, compute, identity-protection, and database resource configurations.

The following table lists the roles and policies that Cortex Data Security uses for Automations:

| Role or policy                                                                                 | Description                                                                                                                                            | Created when                   |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| [Automation Role (automationRole-{suffix})](automations/automation-role-automationrole-suffix) | Custom Azure RBAC role that grants the Cortex Data Security Service Principal write and delete access on customer resources for automated remediation. | Automation capability enabled. |

## About automation permission scopes for unified Cortex Data Security platform cloud content packs

The unified Cortex Data Security platform cloud content packs (AWS, Azure, and GCP) require a defined set of automation permissions to enable full integration with your cloud environment. Review the following before configuring access:

* **Forward compatibility**: The permission set declared by each pack covers both currently available commands and commands planned for future releases. This eliminates the need to re-authorize permissions with each pack update.
* **Granular review**: To see the permissions required for a specific command, refer to the Command Details section in the pack documentation.
* **Custom scoping**: If your security policy requires permissions more restrictive than the recommended defaults, use a custom deployment template to define your access levels manually.

{% hint style="warning" %}
Reducing permissions below the recommended level may cause specific commands to fail or limit functionality in future pack updates.
{% endhint %}
