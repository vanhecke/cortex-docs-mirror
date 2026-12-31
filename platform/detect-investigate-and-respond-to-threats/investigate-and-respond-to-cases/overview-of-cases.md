# Overview of cases
> Understand how cases work in Cortex.
Applies to: XDR CLOUD-PM CLOUD-RT AGENTIX
Other versions: XSIAM `../investigation-and-response/overview-of-cases.md`
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/overview-of-cases, cortex-cloud-posture-management/cases-and-issues/overview-of-cases, cortex-cloud-runtime-security/cases-and-issues/overview-of-cases, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases

Understand how cases work in Cortex.

**Warning:**
### Prerequisite

To work with cases, an administrator must configure your user role with specific RBAC permissions. Permissions must be enabled in the following order:

1. **Playbooks**: This component (under **Investigation & Response** → **Automations**) must be set to **Enabled** first. Role-level permissions determine your ability to create new playbooks or edit those marked as **Public**. Specific access to individual custom playbooks and scripts is managed at the object level. For detailed information on the access model, see [Access to playbooks](../../configure-cortex-xsiam/automations/playbooks/access-to-playbooks.md).
2. **Cases and Issues**: Once **Playbooks** are enabled, you can set **Cases and Issues** (under **Cases & Issues**) to **View** or **View/Edit**. This is also required to view the results of playbooks executed within a case.
