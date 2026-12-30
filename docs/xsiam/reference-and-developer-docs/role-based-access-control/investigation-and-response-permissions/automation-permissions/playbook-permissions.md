# Playbook permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Investigation and Response permissions > Automation permissions > Playbook permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/playbook-permissions
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM playbooks and automated response workflows.
Playbooks are automated response workflows. By default, the **Playbooks** permission is set to **Disabled**. To set it to **Enabled**, you must first set **Scripts** to **Enabled**. When you enable **Playbooks**, you can then set **Cases and Issues** to View or View/Edit.

> **Note:** ### Important
>
> **Note:** Playbooks are a prerequisite for the entire Investigation & Response workspace. You cannot set Cases and Issues to View/Edit unless Playbooks is Enabled.

Cortex XSIAM enforces least-privileged per-object access by allowing you to manage access for custom (user-defined) playbooks. For more information, see [Manage access to objects](../../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management.md).

- Enabled: Create, edit, and delete playbooks
- Enabled: Enable/disable playbooks
- Enabled: Import and duplicate playbooks
- Enabled: Select a playbook on Issues
- Enabled: View the visual task-flow of a playbook
- Enabled: See the "Work Plan" within a case, when they have access to **Cases and Issues** (under **Cases & Issues**)
- Enabled: **Create Playbooks**: Enables all methods for adding playbooks to Cortex XSIAM. This includes the **Build New Playbook** button, as well as the ability to **Duplicate**, **Attach**, or **Detach** playbooks. The user who performs these actions is automatically designated as the **Owner**.
- Enabled: **Edit Public Playbooks**: Allows the user to modify custom playbooks set to **Public**, even if they are not the Owner.
- Enabled: **Unlock**: Enables unlocking playbooks locked by other users during concurrent editing and overrides the lock when another user is editing.
> **Playbooks** can only be **Enabled** when **Scripts** are **Enabled** first.
 | - SOC Tier-1 and 2 Analysts and Threat Hunters: Need visibility into playbooks but should not modify them.
- SOC Tier 3 Analysts: Run playbooks on issues.
- Security Engineer: Security Engineers need full playbook capabilities for advanced development.
 |
| Disabled   | Cannot access the Playbooks page, view any playbook configurations, see the playbook execution status (unless they access to the issue), and access the Workplan in cases/issues.
> **Note:**
> **Playbooks** can only be **Disabled** after **Cases and Issues** (under **Cases & Issues**) are set to **None** first.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                          |

**Required and recommended permissions**

To build a functional playbook, an engineer typically needs the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Scripts | Enabled with checkboxes selected | Enabled with **Scripts** and **Create Scripts** selected. Most playbook tasks are actually scripts. You cannot configure the inputs/outputs of a task effectively without script visibility. |
| Integrations | View | Strongly Recommended. Required to see which external tools (e.g., VirusTotal, Slack, Active Directory) are available to be used as tasks. |
| Cases and Issues | View/Edit | Required to set playbook on issues (trigger playbooks). Otherwise set to view (minimum). Playbooks run on issues; Workplan needs all three permissions. |
| Action Center | View/Edit | Recommended. Since many playbooks execute remediation (e.g., Isolate), the Action Center is where those specific tasks are tracked and audited. |
| Playground | View/Edit | Recommended to test commands. |
| Dashboards | Enabled | Recommended. Dashboard events trigger playbook views. |
