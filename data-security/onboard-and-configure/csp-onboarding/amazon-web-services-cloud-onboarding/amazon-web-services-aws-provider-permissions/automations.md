---
description: >-
  Review the Amazon Web Services (AWS) Automations permissions that Cortex Data
  Security requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-data-security
---

# Automations permissions

Conditional (opt-in). Lets Cortex Data Security execute manual and automatic response and orchestration actions on customer AWS resources, via built-in quick actions, playbooks, and custom responses authored by the customer.

The following table lists the roles and policies that Cortex Data Security uses for Automations:

| Role or policy                                                                                         | Description                                                                                                                                                                                                                                                                                                                                     | Created when                   |
| ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| [Automation Policy (Cortex-Automation-Policy)](automations/automation-policy-cortex-automation-policy) | A customer-managed policy that grants the Base capability's `CortexPlatformRole` write and delete actions across multiple AWS service categories (EC2, S3, IAM, KMS, Lambda, RDS, EKS, ECS, SSM, Secrets Manager, and others) so Cortex Data Security can execute response and remediation playbooks against any resource the playbook targets. | Automation capability enabled. |

## About automation permission scopes for unified Cortex platform cloud content packs

The unified Cortex platform cloud content packs (AWS, Azure, and GCP) require a defined set of automation permissions to enable full integration with your cloud environment. Review the following before configuring access:

* **Forward compatibility**: The permission set declared by each pack covers both currently available commands and commands planned for future releases. This eliminates the need to re-authorize permissions with each pack update.
* **Granular review**: To see the permissions required for a specific command, refer to the Command Details section in the pack documentation.
* **Custom scoping**: If your security policy requires permissions more restrictive than the recommended defaults, use a custom deployment template to define your access levels manually.

{% hint style="warning" %}
Reducing permissions below the recommended level may cause specific commands to fail or limit functionality in future pack updates.
{% endhint %}
