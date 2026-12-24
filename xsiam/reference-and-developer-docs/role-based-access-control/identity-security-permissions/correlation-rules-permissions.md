---
description: Control access to Cloud Identity Security correlation rules in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Correlation Rules permissions

**Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

**What it controls in Cortex XSIAM:** Identity correlation rules, which link a person's accounts across identity providers, cloud platforms, and SaaS applications into one unified human identity. Users manage them by going to **Settings** → **Configurations** → **Identity Configuration** → **Correlation Rules**. For more information, see [Unified Human Identity Correlation Rules](../../../cloud-security/cortex-cloud-identity-security/unified-human-identities/unified-human-identity-correlation-rules).

| Permission | Description                                                                                                                                                                                    | Roles Example                                                                                                                                                                     |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| None       | No access to identity correlation rules.                                                                                                                                                       | SOC Tier-1 Analyst: Correlation rules aren't part of triage.                                                                                                                      |
| View       | Read-only access to identity correlation rules and their details.                                                                                                                              | <ul><li>SOC Tier-2 and 3 Analysts: Understand how accounts are linked into a unified human identity.</li><li>Threat Hunter: Reference correlation logic during hunting.</li></ul> |
| View/Edit  | All View capabilities, plus creating, editing, and deleting custom rules; enabling, disabling, and reordering all rules; and previewing rule matches. System rules can't be edited or deleted. | Security Engineer: Create and maintain identity correlation rules.                                                                                                                |

## Required and recommended permissions

Consider adding the following permissions:

| Permission        | Permission Level | Reason                                                                                                                                                                                   |
| ----------------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identity Security | View             | Recommended. Lets users see the unified human identities that correlation rules create, under **Modules** → **Identity Security** → **Identity Asset Inventory** → **Human Identities**. |
| Audit             | View             | Recommended to track changes to correlation rules.                                                                                                                                       |
