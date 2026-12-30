# Overview of cases

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Overview of cases
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases
Products: cortex-xsiam
Summary: Learn how cases group security issues, support investigations, and track responses through resolution in Cortex XSIAM.
Understand how cases work in Cortex XSIAM.

Cases group related security issues, evidence, assets, and response actions.

Use them to prioritize investigations, assign ownership, and track resolution.

Cortex XSIAM - cases preserve context throughout the incident lifecycle.

### Explore case concepts

* what-are-cases
* resolving-cases-with-ai
* case-lifecycle
* case-thresholds
* case-scope-and-impact
* case-and-issue-domains
* overview-of-case-teams-and-roles

> **Warning:** ### Prerequisite
>
> **Warning:** To work with cases, an administrator must configure your user role with specific RBAC permissions. Permissions must be enabled in the following order:
>
> **Warning:** 1. **Playbooks**: This component (under **Investigation & Response** → **Automations**) must be set to **Enabled** first. Role-level permissions determine your ability to create new playbooks or edit those marked as **Public**. Specific access to individual custom playbooks and scripts is managed at the object level. For detailed information on the access model, see [Access to playbooks](../../configure-cortex-xsiam/automations/playbooks/access-to-playbooks.md).
> 2. **Cases and Issues**: Once **Playbooks** are enabled, you can set **Cases and Issues** (under **Cases & Issues**) to **View** or **View/Edit**. This is also required to view the results of playbooks executed within a case.
>
> **Warning:** For more information on setting RBAC permissions, see [Role permissions by component](../../reference-and-developer-docs/role-based-access-control/role-permissions-by-component.md).
