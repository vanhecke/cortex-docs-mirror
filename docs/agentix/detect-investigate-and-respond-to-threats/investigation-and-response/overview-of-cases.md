# Overview of cases

Path: Cortex AgentiX Documentation > Detect, Investigate, and Respond to Threats > Investigation and Response > Overview of cases
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases
Products: cortex-agentix
Summary: Understand case investigation, triage, and response workflows in Cortex AgentiX.
Understand how cases work in Cortex AgentiX.

> **Warning:** ### Prerequisite
>
> **Warning:** To work with cases, an administrator must configure your user role with specific RBAC permissions. Permissions must be enabled in the following order:
>
> **Warning:** 1. **Playbooks**: This component (under **Investigation & Response** → **Automations**) must be set to **Enabled** first. Role-level permissions determine your ability to create new playbooks or edit those marked as **Public**. Specific access to individual custom playbooks and scripts is managed at the object level. For detailed information on the access model, see [Access to playbooks](../../configure-cortex-agentix/automations/playbooks/access-to-playbooks.md).
> 2. **Cases and Issues**: Once **Playbooks** are enabled, you can set **Cases and Issues** (under **Cases & Issues**) to **View** or **View/Edit**. This is also required to view the results of playbooks executed within a case.
