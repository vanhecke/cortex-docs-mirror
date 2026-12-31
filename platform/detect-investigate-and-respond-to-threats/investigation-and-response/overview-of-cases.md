# Overview of cases
> Learn how cases group security issues, support investigations, and track responses through resolution in Cortex XSIAM.
Applies to: XSIAM
Other versions: XDR CLOUD-PM CLOUD-RT AGENTIX `../investigate-and-respond-to-cases/overview-of-cases.md`
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases

Understand how cases work in Cortex XSIAM.

Cases group related security issues, evidence, assets, and response actions.

Use them to prioritize investigations, assign ownership, and track resolution.

Cortex XSIAM - cases preserve context throughout the incident lifecycle.

### Explore case concepts

* [what-are-cases](overview-of-cases/what-are-cases.md)
* [resolving-cases-with-ai](overview-of-cases/resolving-cases-with-ai.md)
* [case-lifecycle](overview-of-cases/case-lifecycle.md)
* [case-thresholds](overview-of-cases/case-thresholds.md)
* [case-scope-and-impact](overview-of-cases/case-scope-and-impact.md)
* [case-and-issue-domains](overview-of-cases/case-and-issue-domains.md)
* [overview-of-case-teams-and-roles](overview-of-cases/overview-of-case-teams-and-roles.md)

**Warning:**
### Prerequisite

To work with cases, an administrator must configure your user role with specific RBAC permissions. Permissions must be enabled in the following order:

1. **Playbooks**: This component (under **Investigation & Response** → **Automations**) must be set to **Enabled** first. Role-level permissions determine your ability to create new playbooks or edit those marked as **Public**. Specific access to individual custom playbooks and scripts is managed at the object level. For detailed information on the access model, see [Access to playbooks](../../configure-cortex-xsiam/automations/playbooks/access-to-playbooks.md).
2. **Cases and Issues**: Once **Playbooks** are enabled, you can set **Cases and Issues** (under **Cases & Issues**) to **View** or **View/Edit**. This is also required to view the results of playbooks executed within a case.

For more information on setting RBAC permissions, see [Role permissions by component](../../reference-and-developer-docs/role-based-access-control/role-permissions-by-component.md).
