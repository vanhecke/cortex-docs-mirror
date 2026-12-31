# Overview of case teams and roles
> Learn how Cortex case teams assign roles and control sensitive case access.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/overview-of-case-teams-and-roles, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/overview-of-cases/overview-of-case-teams-and-roles, cortex-cloud-posture-management/cases-and-issues/overview-of-cases/overview-of-case-teams-and-roles, cortex-cloud-runtime-security/cases-and-issues/overview-of-cases/overview-of-case-teams-and-roles, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/overview-of-case-teams-and-roles

[only XSIAM]

You can assign individual users and entire user groups to a case team in Cortex XSIAM. AI agents that you dispatch to a case also join the case team and are listed with the other team members. For sensitive or high-risk cases, you can restrict access to a case so that only assigned case team members can see or take action.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

You can assign individual users and entire user groups to specific roles within a case team. AI agents that you dispatch to a case also join the case team and are listed with the other team members. For sensitive or high-risk cases, you can restrict access to a case so that only assigned case team members can see or take action.

[/only]

## Key benefits of case teams

Assigning a case team is beneficial for:

* **Staging team assignment prior to final ownership:** Engage multiple users and user groups early in the process, allowing team members to collaborate and evaluate the case before assigning a single final owner.
* **Defining clear roles and responsibilities:** Establish clear boundaries and ownership for everyone involved in the case.
* **Restricting access to sensitive or high-risk cases:** Assign specific team members and user groups, and restrict case access so that only the defined team can view it.
* **Coordinating multi-team efforts:** Smoothly coordinate tasks when multiple distinct teams are involved in an investigation.

## Case team roles

You can assign the following roles within a case team. These roles serve as labels to indicate a team member's level of involvement and do not grant additional permissions or access.

For the **Contributor** and **Watcher** roles, you can assign individual users or user groups. Dispatched agents are added as contributors.

| Role | Description |
|---|---|
| **Assignee** | The primary owner responsible for managing and resolving the case. |
| **Contributor** | Team members actively assisting with specific case tasks. |
| **Watcher** | Users who need to monitor case updates but aren't directly assigned to tasks. |

AI agents can also be members of a case team. Agents that you dispatch to a case, and agents triggered on the case's issues, are added to the case team automatically and are marked with an agent icon. You can't change an agent's role. For more information, see [Dispatch an agent on a case](../analyze-and-resolve-cases/additional-case-actions/dispatch-an-agent-on-a-case.md).

## Case access and visibility

[only XSIAM]

You can control case visibility by adjusting a case’s **General Access** setting to **Team Only** under **Manage case team**. By default, visibility is set to **Case Scope**.

The following table describes the different case access levels.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

You can control case visibility by adjusting a case’s **General Access** settings under **Manage case team**. By default, visibility is set to **Case Scope**.

[/only]

[only XDR]

The following table describes the different access levels.

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

The following table describes the different case access levels.

[/only]

| Case access level | Description |
|---|---|
| **Case Scope (Default)** | **Organization-wide access:** Any user in the organization with the appropriate Scope-Based Access Control (SBAC) scope can view the case.; **Permission requirements:** Users still require the appropriate Role-Based Access Control (RBAC) permissions to view, edit, or execute playbooks and automations. |
| **Team Only** | Restricts case access exclusively to assigned team members. **Access Control:** Only assigned case team members can view or take action on the case.; **Assigned team:** A case must have assigned collaborators or watchers before it can be set to **Team Only**. If a **Team Only** case has no assigned team members, its access automatically reverts to **Case Scope**.; **Management rights:** Once a case is set to **Team Only**, only existing team members can add or remove watchers and collaborators.; **SBAC requirements:** Team members gain full access to the case itself. However, access to underlying case data and related objects (such as issues and assets) remains strictly governed by their assigned SBAC role.; **RBAC requirements:** Team members still require the necessary RBAC permissions to view, edit, or run playbooks and automations on the case.; **Admin access rights:** Users with the **Instance Admin** and **Account Admin** roles cannot be scoped out of cases. They bypass both Case Scope and Team Only restrictions and will always have full access to all cases. |

[only XSIAM]

For more information see [Assign a case team and restrict access](../analyze-and-resolve-cases/additional-case-actions/assign-a-case-team-and-restrict-access.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

For more information, see [Assign a case team and restrict access](../analyze-and-resolve-cases/additional-case-actions/assign-a-case-team-and-restrict-access.md).

[/only]
