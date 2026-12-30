# Script permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Investigation and Response permissions > Script permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/investigation-and-response-permissions/script-permissions
Products: cortex-agentix
Summary: Configure Cortex AgentiX permissions for accessing, creating, sharing, and running automation scripts, including elevated scripts.
The Scripts permission is a foundational administrative and operational tool. In Cortex AgentiX, scripts (primarily Python-based) are the engine behind automated enrichment, complex data manipulation, and custom remediation actions.. For more information, see [Scripts](../../../../automations/scripts.md).

> **Warning:** ### Caution
>
> **Warning:** Scripts are a prerequisite for Playbooks. You cannot set Playbooks to Enabled unless Scripts is Enabled.
>
> **Warning:** By enabling the Scripts component and selecting **Create scripts that will run with super user**, users gain unrestricted access to sensitive system resources. Because these scripts bypass standard security controls, this permission must be strictly limited to Security Engineers and Administrators.

Cortex AgentiX enforces least-privileged per-object access by allowing you to manage access for custom (user-defined) scripts. For more information, see [Manage access to objects](../../../manage-access-to-objects.md).

- Enabled: **Create Scripts**: Enables all methods for adding scripts to Cortex AgentiX. This includes the **New Script** button, as well as the ability to **Attach**, **Duplicate**, or **Detach** scripts. The user who performs these actions is automatically designated as the **Owner**.
- Enabled: **Edit Public Scripts**: Allows the user to modify custom scripts set to **Public**, even if they are not the Owner.
- Enabled: **Create scripts that will run with super user**: Create scripts that will run with super user, which enables users to create scripts with elevated privileges, and users can mark scripts as high risk. Scripts that run with superuser can access all system resources. If unchecked, users can only create standard scripts.
> Users can also view and edit Lists (under **Settings** → **Configurations** → **Object Setup** → **Lists**) provided they have Cases & Issues permissions.
 | - SOC Tier 1, 2, and 3 Analysts and Threat Hunters: Should not do script editing, but need visibility into automation workflows.
- Security Engineer: Security Engineers need full script capabilities for advanced development.
 |
| Disabled  | Cannot access the Scripts page, view any script configurations, see script execution results, or access any automation scripts in any context.
> **Note:**
> **Scripts** can only be **Disabled** after first setting **Playbooks** to **Disabled** and **Playground** to **None**.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                        |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Playbooks | Enabled | Strongly recommended, as scripts are almost always the building blocks inside a playbook. To build an automated workflow, you need both. |
| Cases and Issues | View | Strongly recommended, as script execution results are tied to cases. |
| Playground | View/Edit | View/Edit: Recommended to test scripts before deploying (especially Super User scripts). |
| Credentials | View | View: Recommended for scripts that require API keys or tokens to talk to external 3rd-party integrations (e.g., VirusTotal, ServiceNow). |
| Query Center | View | Recommended for scripts designed to pull and parse XQL data for custom reporting. |
