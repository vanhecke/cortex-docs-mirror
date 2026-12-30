# Cortex Agentic Assistant Agents

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Cortex Agentic Assistant permissions > Cortex Agentic Assistant Agents
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/cortex-agentic-assistant-permissions/cortex-agentic-assistant-agents
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/cortex-agentic-assistant-permissions/cortex-agentic-assistant-agents
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Configure Cortex Agentic Assistant Agents permissions in Cortex XSIAM.

**Cortex Agentic Assistant Agents**

Controls whether a user can access and interact with the Cortex Agentic Assistant, including managing actions and agents. This is the base permission required for any assistant interaction.

- None: The assistant panel is disabled. Users cannot use natural language queries or access the Agentic Assistant Hub. — 
- View/Edit: Interact with Agents
- View/Edit: Manage Actions
- View/Edit: Manage Agents
- View/Edit: Agents Admin

**Cortex Agentic Assistant Agents sub-permissions**

- Interact with Agents: Checked: The user can take actions, such as sending messages and queries to the assistant, starting new conversations with agents, and executing insight actions (Add as IOC, etc).
- Interact with Agents: Unchecked: The user can view the assistant panel, home screen, Agentic Assistant Hub (read-only, based on the parent View/Edit level), chat history, and previous conversations. The user can also view insights cards for IPs, hashes, and domains.
- Manage Actions: Checked: Users can manage actions, register scripts as agent actions, and configure action parameters and descriptions.
- Manage Actions: Unchecked: The user can view the Actions tab in the Agentic Assistant Hub (read-only, browse available actions and their configurations. They can also view action details, parameters, and descriptions.
- Manage Agents: Checked: Users can manage agents, configure agent instructions, and assign/remove actions from agents.
- Manage Agents: Unchecked: Users can view the Agents tab in the Agentic Assistant Hub, browse available agents, and their configurations. They can also view agent details, descriptions, and assigned actions.
- Agents Admin: Checked: Users can edit/delete any agent, including system agents, configure custom instructions for system agents, and manage organization-wide agent settings. The user can override all agent ownership restrictions.
- Agents Admin: Unchecked: The user cannot edit system agents, cannot edit agents created by other users, and cannot manage organization-wide agent configurations.
> If **Manage Agents** is checked, the user can only edit their own agents.
 |                                                      |

**Required and recommended permissions**

Consider adding the following permissions:

- Cases & Issues: View: Required. Agent conversations reference cases and issues.
- Cases & Issues: View/Edit: Strongly recommended. Agents can modify case status and assign analysts.
- Threat Intelligence (under Threat Management): View: Required. Agents perform Indicator lookups and enrichment.
- Threat Intelligence (under Threat Management): View/Edit: Strongly recommended for Indicator actions. Agents can create/modify Indicators.
- Query Center: View: Required. Agents generate and execute XQL queries.
- Query Center: View/Edit: Strongly recommended. Agents execute queries on behalf of users.
- Scripts & Playbooks: View: Required. Register scripts as agent actions. Agents can suggest and reference playbooks.
- Scripts & Playbooks: View/Edit: Strongly recommended. Create scripts to register as actions; needed for full action builder workflow
- Dashboards: Enabled — Strongly recommended to view the Command Center dashboard with agent integration.
- Forensics: View — Recommended. Agents can reference forensic data in investigations.
- Host Insights: View — Recommended. Agents can reference host/endpoint data.
- Marketplace: View/Edit — Recommended to install content packs with agent definitions and actions.
- Integrations: View/Edit — Recommended to configure integrations that agents use as data sources.
