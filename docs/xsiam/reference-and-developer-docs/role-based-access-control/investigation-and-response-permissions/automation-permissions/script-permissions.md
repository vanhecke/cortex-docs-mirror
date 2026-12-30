# Script permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Investigation and Response permissions > Automation permissions > Script permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/script-permissions
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM scripts for automation and remediation.
The Scripts permission is a foundational administrative and operational tool. In Cortex XSIAM, scripts (primarily Python-based) are the engine behind automated enrichment, complex data manipulation, and custom remediation actions.. For more information, see [Scripts](../../../../configure-cortex-xsiam/automations/scripts.md).

> **Warning:** Scripts are a prerequisite for Playbooks. You must enable scripts first; otherwise, you cannot enable Playbooks.
>
> **Warning:** By enabling the Scripts component and selecting **Create scripts that will run with super user**, users gain unrestricted access to sensitive system resources. Because these scripts bypass standard security controls, this permission must be strictly limited to Security Engineers and Administrators.

Cortex XSIAM enforces least-privileged per-object access by allowing you to manage access for custom (user-defined) scripts. For more information, see [Manage access to objects](../../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management.md).

- Enabled: **Create Scripts**: Enables all methods for adding scripts to Cortex XSIAM. This includes the **New Script** button, as well as the ability to **Attach**, **Duplicate**, or **Detach** scripts. The user who performs these actions is automatically designated as the **Owner**.
- Enabled: **Edit Public Scripts**: Allows the user to modify custom scripts set to **Public**, even if they are not the Owner.
- Enabled: **Create scripts that will run with super user**: Create scripts that will run with super user, which enables users to create scripts with elevated privileges, and users can mark scripts as high risk. Scripts that run with superuser can access all system resources. If unchecked, users can only create standard scripts.
> Users can also view and edit Lists (under **Settings** → **Configurations** → **Object Setup** → **Lists**) provided they have Cases & Issues permissions.
 | - SOC Tier 1, 2, and 3 Analysts and Threat Hunters: Should not do script editing, but need visibility into automation workflows.
- Security Engineer: Security Engineers need full script capabilities for advanced development.
 |
| Disabled  | Cannot access the Scripts page, view any script configurations, see script execution results, or access any automation scripts in any context.
> **Warning:**
> **Scripts** can only be **Disabled** after first setting **Playbooks** to **Disabled** and **Playground** to **None**.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                        |

### **Required and recommended permissions for Scripts**

Consider adding the following permissions:

- Playbooks: Enabled — Strongly recommended, as scripts are almost always the building blocks inside a playbook. To build an automated workflow, you need both.
- Cases and Issues: View — Strongly recommended, as script execution results are tied to cases.
- Credentials: View — View: Recommended for scripts that require API keys or tokens to talk to external 3rd-party integrations (e.g., VirusTotal, ServiceNow).
- Action Center: View: Strongly recommended to view script execution history in the Action Center.
- Action Center: View/Edit: Strongly recommended, as many scripts trigger response actions (like Isolate); the Action Center tracks these executions.
- Playground: View/Edit — View/Edit: Recommended to test scripts before deploying (especially Super User scripts).
- Query Center: View — Recommended for scripts designed to pull and parse XQL data for custom reporting.
