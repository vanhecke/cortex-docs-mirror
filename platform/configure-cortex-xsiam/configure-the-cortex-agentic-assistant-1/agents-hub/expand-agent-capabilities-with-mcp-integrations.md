# Expand agent capabilities with MCP integrations
> Connect MCP integrations to extend the Agentic Assistant capabilities in Cortex.
Applies to: XSIAM AGENTIX
Other versions: CLOUD-PM CLOUD-RT `../../../onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agents-hub/expand-agent-capabilities-with-mcp-integrations.md`; XDR `../../../configure-cortex-xdr/configure-and-deploy-cortex-xdr/configure-the-cortex-agentic-assistant/agents-hub/expand-agent-capabilities-with-mcp-integrations.md`; XDR `../../../onboard-cortex-xdr/post-deployment-steps/configure-the-cortex-agentic-assistant/agents-hub/expand-agent-capabilities-with-mcp-integrations.md`
src: cortex-xsiam/configure-cortex-xsiam/configure-the-cortex-agentic-assistant-1/agents-hub/expand-agent-capabilities-with-mcp-integrations, cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agents-hub/expand-agent-capabilities-with-mcp-integrations

[only XSIAM]

The Cortex Agentic Assistant supports native interaction with external environments through the Model Context Protocol (MCP). Agentic Assistant agents can use tools from third-party MCP servers to retrieve data and perform tasks in external systems. For example, an agent can open a Jira issue or check GitHub to see if security scans in a workflow are being bypassed.

The Cortex Agentic Assistant connects to external MCP servers using streamable HTTP and supports both OAuth-based and Authless servers. The MCP server must be accessible through a URL. To communicate with third-party MCP servers, install the relevant content pack from Marketplace and configure an integration instance. The integration connects to the third-party MCP server to discover available tools and automatically generate agentic actions.

[/only]

[only AGENTIX]

The Cortex Agentic Assistant connects agents to external tools with Model Context Protocol (MCP) integrations. Agents use third-party MCP server tools to retrieve data and perform tasks in external systems. For example, an agent can open a Jira issue or check whether security scans are bypassed in GitHub workflows.

Cortex Agentic Assistant connects to external MCP servers through streamable HTTP. It supports OAuth-based and authless servers. The MCP server must be accessible through a URL. Install the relevant Cortex Marketplace content pack and configure an MCP integration instance. The integration discovers available tools and automatically generates agentic actions.

[/only]

**Note:**
For agentic actions to be created from tools on an MCP server, the tools must have input and output descriptions on the MCP server. These descriptions are required for Cortex to understand the tools' capabilities and the correct use cases.

### Configure MCP integrations

[only XSIAM]

To find MCP content packs, go to **Settings** → **Marketplace** and, under **Types,** filter for **MCP**. Examples of MCP content packs include:

[/only]

[only AGENTIX]

To find MCP content packs, go to **Settings** → **Marketplace**. Under **Types**, filter for **MCP**. Examples include:

[/only]

* Cloudflare MCP
* GitHub MCP
* Atlassian Cloud MCP

[only XSIAM]

You can also use the Generic MCP content pack to connect to MCP servers that do not have their own specific content pack. Each MCP integration includes instructions for providing the required parameters, such as the URL and authentication details.

[/only]

[only AGENTIX]

Use the **Generic MCP** content pack for MCP servers without a dedicated content pack. Each MCP integration includes required URL and authentication parameters.

[/only]

You can create multiple integration instances for each MCP integration. For example, you might configure one instance of the **GitHubMCP** integration to connect to an environment with read tools and another instance to connect to an environment with both read and write tools. In addition, the **GenericMCP** integration can be used to connect to multiple MCP servers, each with a separate integration instance.

When you **Test** the integration instance, Cortex verifies server connectivity.

[only XSIAM]

**Note:**
If using OAuth-based authentication, the **Test** button returns an error containing the command to run in the playground to test the connection.

[/only]

[only AGENTIX]

**Note:**
If you are using OAuth-based authentication, the **Test** button returns an error containing the command to run in the playground in order to test the connection.

[/only]

All configured MCP integration instances can be viewed in the **Settings** → **Data Sources & Integrations** page. You can view each integration instance and verify the status of the connection, **Test** the connection, enable or disable the integration instance, and view the last discovery timestamp.

### Manage MCP tool actions

[only XSIAM]

The integration instance checks hourly for new or changed tools exposed by the third-party MCP server. The same checks are also performed every time an integration instance is saved. All discovered tools are automatically registered as AI actions, with the type **MCP Tool**. Actions are created once per MCP integration instance. If you have multiple integration instances for the same MCP server, multiple actions are created for the same tools. The server name, the tool name, and the name of the integration instance are all included in the name of the action. Actions created through tool discovery are system actions. The actions cannot be edited, but you can enable and disable them and also select or clear the checkbox to mark the action as a sensitive action that requires manual approval. By default, all actions registered from MCP servers are marked as sensitive.

**Note:**
* If an MCP tool is removed from the MCP server, the action becomes unavailable due to missing content. If the tool is restored on the MCP server, the action is automatically re-enabled.
* If you have a development and production tenant, you can push actions created from MCP tools from development to production.

[/only]

[only AGENTIX]

The integration instance checks hourly for new or changed third-party MCP server tools. Checks also run whenever you save an integration instance. Discovered tools are automatically registered as AI actions of type **MCP Tool**. Actions are created for each MCP integration instance. Multiple instances for the same MCP server create multiple actions for the same tools. Each action name includes the server, tool, and integration-instance names. Tool discovery creates system actions. You cannot edit these actions. You can enable or disable them. You can also mark actions as sensitive, requiring manual approval. By default, all MCP server actions are sensitive.

**Note:**
* If an MCP tool is removed from the MCP server, the action will be unavailable due to missing content. If the tool is restored on the MCP server, the action is automatically re-enabled.
* If you have a development and a production tenant, you can push actions created from MCP tools from development to production.

[/only]

### Control MCP tool permissions

[only XSIAM]

To use MCP tool actions, they must be added to custom agents in the **Agentic Assistant Hub**. By default, all users with access to the custom agent can use all of the available tools. To restrict access to MCP tools, go to **Settings** → **Configurations** → **Data Collection** → **Integration Permissions**. You can restrict access for MCP integration instance commands to one or more roles. If you restrict access, only users in the permitted roles can use these actions.

[/only]

[only AGENTIX]

Add MCP tool actions to custom agents in the **Agentic Assistant Hub**. By default, all users with custom agent access can use its available tools. To restrict MCP tool access, go to **Settings** → **Configurations** → **Data Collection** → **Integration Permissions**. Restrict MCP integration instance commands to one or more roles. Only users in permitted roles can use restricted actions.

[/only]
