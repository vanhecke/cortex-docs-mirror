# Assign a case team and restrict access
> Assign case teams and restrict access to sensitive investigations in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/additional-case-actions/assign-a-case-team-and-restrict-access, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/additional-case-actions/assign-a-case-team-and-restrict-access, cortex-cloud-posture-management/cases-and-issues/analyze-and-resolve-cases/additional-case-actions/assign-a-case-team-and-restrict-access, cortex-cloud-runtime-security/cases-and-issues/analyze-and-resolve-cases/additional-case-actions/assign-a-case-team-and-restrict-access, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/additional-case-actions/assign-a-case-team-and-restrict-access

[only XSIAM]

In Cortex XSIAM you can assign individual users and entire user groups to specific roles within a case team. For sensitive or high-risk cases, you can also restrict access to a case to Team Only so that only assigned case team members can see or take action.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

You can assign individual users, and entire user groups to specific roles within a case team. For sensitive or high-risk cases, you can also restrict access to a case so that only assigned case team members can see or take action.

[/only]

For more information about the different team roles and case access and visibility, see [Overview of case teams and roles](../../overview-of-cases/overview-of-case-teams-and-roles.md).

### Important considerations

Before restricting access or assigning teams, keep the following rules in mind:

[only XSIAM CLOUD-PM CLOUD-RT]

* **Permissions required:** To change the access settings of a case, you must have the **Restrict Case Access** permission under **Cases & Issues**.
* **Team management:** When case access is restricted to **Team Only**, only assigned team members have permission to add new team members to the case and dispatch agents on a case.
* **Team access:** When case access is restricted to **Team Only**, assigned team members require the relevant RBAC and SBAC roles to view case data and take actions on the case. For more information see [Overview of case teams and roles](../../overview-of-cases/overview-of-case-teams-and-roles.md).
* **Automatic reversion:** If a case has no assigned team members, the scope automatically reverts to **Case Scope**.
* **Audit trail:** Any changes made to the case assignee or the case team are permanently recorded in the **Case Timeline**.

[/only]

[only XDR]

* **Permissions required:** To change the scope and access of a case, you must have the **Restrict Case Access** permission under **Cases & Issues**.
* **Team management:** When case access is restricted to **Team Only**, only assigned team members have permission to add new team members to the case and dispatch agents on a case.
* **Team access:** When case access is restricted to **Team Only**, assigned team members require the relevant RBAC and SBAC roles to view case data and take actions on the case. For more information, see [Overview of case teams and roles](../../overview-of-cases/overview-of-case-teams-and-roles.md).
* **Automatic reversion:** If a case has no assigned team members, the scope automatically reverts to **Case Scope**.
* **Audit trail:** Any changes made to the case assignee or the case team are permanently recorded in the **Case Timeline**.

[/only]

[only AGENTIX]

* **Permissions required:** To change the access settings of a case, you must have the **Restrict Case Access** permission under **Cases & Issues**.
* **Team management:** When case access is restricted to **Team Only**, only assigned team members have permission to add new team members to the case and dispatch agents on a case.
* **Team access:** When case access is restricted to **Team Only**, assigned team members require the relevant RBAC and SBAC roles to view case data and take actions on the case. For more information, see [Overview of case teams and roles](../../overview-of-cases/overview-of-case-teams-and-roles.md).
* **Automatic reversion:** If a case has no assigned team members, the scope automatically reverts to **Case Scope**.
* **Audit trail:** Any changes made to the case assignee or the case team are permanently recorded in the **Case Timeline**.

[/only]

### How to assign a case team and restrict access

#### **Select the main case assignee**

Click the assignee icon and select a user.

**Note:**
This is the primary owner responsible for managing and resolving the case.

#### **Define the case team**

1. Click **Manage case team**.
2. Add users or user groups, and select their specific roles (Contributor or Watcher).

[only XSIAM]

**Note:**
AI agents can also be members of a case team. Agents that you dispatch to a case, and agents triggered on the case's issues, are added to the case team automatically and are marked with an agent icon. You can't change an agent's role. For more information, see, see [Dispatch an agent on a case](dispatch-an-agent-on-a-case.md).

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

    AI agents can also be members of a case team. Agents that you dispatch to a case, and agents triggered on the case's issues, are added to the case team automatically and are marked with an agent icon. You can't change an agent's role. For more information, see, see [Dispatch an agent on a case](dispatch-an-agent-on-a-case.md).

[/only]

#### **Restrict case access**

Under **General access**, select **Team Only**.

**Note:**
Restricting case access limits visibility exclusively to the main case assignee and any users or user groups assigned to the case team as **Contributor** or **Watcher**.

#### **Save your changes**

#### Alternative methods

You can also run this process using these alternative methods:

* **Agentic Assistant:** Use natural language prompts in the Agentic Assistant to assign a user or user group to roles in the team, and restrict case access.
* **Playbooks:** Create a playbook task that assigns team members and changes the default case scope. For more information, see [Playbook examples](assign-a-case-team-and-restrict-access/playbook-examples.md).
* **API:** Run the **setCase** command with the following arguments:

**setCase arguments**

For more detailed information about using these arguments, see [setCase](../../../../../reference/cortex-commands/cortex-commands-guide/case-commands.md).

[only XSIAM XDR CLOUD-PM AGENTIX]

| `case_team_operation` | Add, replace, or remove team members |
|---|---|
| `case_team_ids` | Specify users (email) or user groups (UUID) |
| `case_team_member_types` | Define the team member type (Individual user or user group) |
| `case_team_roles` | Set the team member role (contributor or watcher) |
| `access_mode` | Set case visibility:

- `CASE_SCOPE`: (default) any user whose scope permits can view the case.

- `TEAM_ONLY`: restricts access to team members only.

You cannot set a case to `TEAM_ONLY` if no case team has been assigned.
|

[/only]

[only CLOUD-RT]

`case_team_operation`: Add, replace, or remove team members
`case_team_ids`: Specify users (email) or user groups (UUID)
`case_team_member_types`: Define the team member type (Individual user or user group)
`case_team_roles`: Set the team member role (contributor or watcher)
`access_mode`: Set case visibility: `CASE_SCOPE`: (default) any user whose scope permits can view the case.; `TEAM_ONLY`: restricts access to team members only. You cannot set a case to `TEAM_ONLY` if no case team has been assigned.

[/only]
