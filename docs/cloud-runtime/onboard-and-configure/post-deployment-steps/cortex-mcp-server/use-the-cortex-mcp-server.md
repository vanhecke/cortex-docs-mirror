# Use the Cortex MCP server

Path: Cortex Cloud Runtime Security > Onboard and Configure > Post-deployment steps > Cortex MCP server > Use the Cortex MCP server
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/cortex-mcp-server/use-the-cortex-mcp-server
Products: cortex-cloud-runtime, cortex-cloud
Summary: Use the Cortex MCP server to access Cortex Cloud capabilities from compatible AI clients.
The Cortex MCP server provides built-in tools to manage cases and issues and conduct investigations.

Built-in tools include, but are not limited to:

* **get_assets**: Fetch all assets, or a filtered subset of assets, based on criteria such as category, region or provider.
* **get_assets_by_id**: Fetch detailed information about the asset specified by the asset ID.
* **get_cases**: Fetch all cases, or a filtered subset of cases matching specific criteria such as domain, status, severity or specific case Id.
* **get_issues**: Fetch all issues, or a filtered subset of issues matching specific criteria such as domain, severity, detection method or specific issue ID.
* **get_assessment_profile_results**: Fetch the results of all or filtered compliance assessments from the Cortex platform.
* **get_filtered_endpoints**: Fetch a filtered list of endpoints managed by the XDR agents based on their status, XDR agent status, and other filters.

When you run the `update` command in the Cortex MCP server, new or updated tools provided by Cortex are automatically downloaded.

You also have the flexibility to create and customize your own tools to fit specific use cases and workflows. For more information, see [Create custom Cortex MCP server tools](create-custom-cortex-mcp-server-tools.md).

**Use case examples**

> **Note:** The built-in tools retrieve information, but do not write to the tenant. You can create your own tools that include write actions. The examples below include both.

* Show me the top ten most critical cases and create a graphical representation for my manager to review.
* Give me the details for case ID 12345 and create a visual timeline.
* Isolate endpoint WIN-123 because it may be compromised.
* Retrieve full details for endpoint XXXX.
* Add a note to case 12345 saying ‘Escalated to Tier 2 for further investigation.
