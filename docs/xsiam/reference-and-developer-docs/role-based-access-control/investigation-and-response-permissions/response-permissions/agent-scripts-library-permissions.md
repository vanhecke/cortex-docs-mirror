# Agent Scripts Library permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Investigation and Response permissions > Response permissions > Agent Scripts Library permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/response-permissions/agent-scripts-library-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/response-permissions-1/agent-scripts-library-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/response-permissions/agent-scripts-library-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Manage Cortex XSIAM endpoint scripts for response, collection, and automation.

The Agents Script Library in the Action Center (**Investigation & Response** → **Response** → **Action Center** → **Agent Script Library**) enables security teams to create, manage, and execute Python scripts on endpoints for response actions, forensic collection, and custom automation.

- None: No access to the Agent Script Library. Users cannot run scripts on endpoints, access script execution history, create, edit, or delete scripts. — 
- View: Users can access the Agent Script Library and view the script list, details, and code. Download the script code and definitions file and view the script history and results. — SOC Analyst Tier-1: Should have visibility into scripts and execution history, but no execution capabilities.
- View/Edit: Run Standard Script
- View/Edit: Run High Risk Script
- View/Edit: Script Configurations

Agent Script Sub-permissions

- Run Standard Scripts: Checked: Full access to run standard scripts in the Action Center (where the **Outcome** column is set to **Standard**), when defining an action (select **Run Endpoint Script**), Agent Management, and can rerun standard script executions and use interactive script mode for standard scripts.
- Run Standard Scripts: Unchecked: Can view standard scripts in the Agent Script Library, but cannot execute standard scripts.
- Run High-Risk Scripts: Checked: Full access to run high-risk scripts in the Action Center (where the **Outcome** column is set to **High-Risk**), when defining an action (select **Run Endpoint Script**), Agent Management, and can rerun High-Risk script executions and use interactive script mode for standard scripts.
- Run High-Risk Scripts: Unchecked: Can view high-risk scripts in the Agent Script Library, but cannot execute standard scripts.
> Consider adding Run Standard Scripts. High-risk scripts permission is typically granted alongside standard scripts.
 | SOC Tier-3 Analysts, Security Engineers, and Threat Hunters.   |
| Script Configurations | Controls the ability to create, edit, clone, and delete scripts in the Agents Script Library. This is separate from the ability to run scripts.
- Checked: Full script management capabilities, including creating, editing, deleting, and saving a script &gt; **Note:** &gt; Only local scripts (created in the tenant) can be edited or deleted. Scripts from content packs can only be viewed or copied.
- Unchecked: Can only view and download scripts.
                                                                                                                                                                                                                                                                                                                                                                                                              | Security Engineer                                              |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Action Center | View | Without Action Center access, users cannot reach the Script Library page. Required. |
| Cases & Issues | View | Strongly recommended as the script execution results link to cases. |
| Agent Administrations | View | Required for endpoint selection for script execution. |
| Live Terminal | View | Often used together. Run scripts for data collection and then use Live Terminal for hands-on investigation. Recommended. |
