# Correlation Rules permissions
> Control access to Cloud Identity Security correlation rules in Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/identity-security-permissions/correlation-rules-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/identity-security-permissions/correlation-rules-permissions

[only XSIAM]

**Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

[/only]

[only XDR]

**Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security or Cloud Runtime Security license.

[/only]

**What it controls in Cortex:** Identity correlation rules, which link a person's accounts across identity providers, cloud platforms, and SaaS applications into one unified human identity. Users manage them by going to **Settings** → **Configurations** → **Identity Configuration** → **Correlation Rules**. For more information, see [Unified Human Identity Correlation Rules](../../../cloud-security/cortex-cloud-identity-security/unified-human-identities/unified-human-identity-correlation-rules.md).

| Permission | Description | Roles Example |
|---|---|---|
| None | No access to identity correlation rules. | SOC Tier-1 Analyst: Correlation rules aren't part of triage. |
| View | Read-only access to identity correlation rules and their details. |

- SOC Tier-2 and 3 Analysts: Understand how accounts are linked into a unified human identity.

- Threat Hunter: Reference correlation logic during hunting.

|
| View/Edit | All View capabilities, plus creating, editing, and deleting custom rules; enabling, disabling, and reordering all rules; and previewing rule matches. System rules can't be edited or deleted. | Security Engineer: Create and maintain identity correlation rules. |

## Required and recommended permissions

Consider adding the following permissions:

| Permission | Permission Level | Reason |
|---|---|---|
| Identity Security | View | Recommended. Lets users see the unified human identities that correlation rules create, under **Modules** → **Identity Security** → **Identity Asset Inventory** → **Human Identities**. |
| Audit | View | Recommended to track changes to correlation rules. |
