# Use the Cortex MCP server
> Use Cortex MCP Server tools to investigate assets, cases, issues, and endpoints, and create custom tools for security workflows.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
Topics: configuration
src: cortex-xsiam/configure-cortex-xsiam/cortex-mcp-server/use-the-cortex-mcp-server, cortex-xdr/configure-cortex-xdr/configure-and-deploy-cortex-xdr/cortex-mcp-server/use-the-cortex-mcp-server, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/cortex-mcp-server/use-the-cortex-mcp-server, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/cortex-mcp-server/use-the-cortex-mcp-server, cortex-agentix/configure-cortex-agentix/cortex-mcp-server/use-the-cortex-mcp-server

The Cortex MCP server provides built-in tools to manage cases and issues and conduct investigations.

[only XDR]

### Built-in tools

[/only]

Built-in tools include, but are not limited to:

[only XSIAM]

* **get\_assets**: Fetch all assets, or a filtered subset of assets, based on criteria such as category, region, or provider.
* **get\_assets\_by\_id**: Fetch detailed information about the asset specified by the asset ID.
* **get\_cases**: Fetch all cases, or a filtered subset of cases matching specific criteria such as domain, status, severity, or a specific case ID.
* **get\_issues**: Fetch all issues, or a filtered subset of issues matching specific criteria such as domain, severity, detection method, or specific issue ID.
* **get\_assessment\_profile\_results**: Fetch the results of all or filtered compliance assessments from the Cortex platform.
* **get\_filtered\_endpoints**: Fetch a filtered list of endpoints managed by the XDR agents based on their status, XDR agent status, and other filters.

[/only]

[only XDR]

* `get_assets` retrieves all assets or a filtered subset.
* `get_assets_by_id` retrieves details for one asset.
* `get_cases` retrieves cases by criteria such as domain, status, or severity.
* `get_issues` retrieves issues by criteria such as domain, severity, or detection method.
* `get_assessment_profile_results` retrieves compliance-assessment results.
* `get_filtered_endpoints` retrieves endpoints using agent status and other filters.

[/only]

[only CLOUD-PM CLOUD-RT]

* **get\_assets**: Fetch all assets, or a filtered subset of assets, based on criteria such as category, region or provider.
* **get\_assets\_by\_id**: Fetch detailed information about the asset specified by the asset ID.
* **get\_cases**: Fetch all cases, or a filtered subset of cases matching specific criteria such as domain, status, severity or specific case Id.
* **get\_issues**: Fetch all issues, or a filtered subset of issues matching specific criteria such as domain, severity, detection method or specific issue ID.
* **get\_assessment\_profile\_results**: Fetch the results of all or filtered compliance assessments from the Cortex platform.
* **get\_filtered\_endpoints**: Fetch a filtered list of endpoints managed by the XDR agents based on their status, XDR agent status, and other filters.

[/only]

[only AGENTIX]

* **get\_assets**: Fetch all assets, or a filtered subset of assets, based on criteria such as category, region, or provider.
* **get\_assets\_by\_id**: Fetch detailed information about the asset specified by the asset ID.
* **get\_cases**: Fetch all cases, or a filtered subset of cases matching specific criteria such as domain, status, severity, or a specific case ID.
* **get\_issues**: Fetch all issues, or a filtered subset of issues matching specific criteria such as domain, severity, detection method, or specific issue ID.
* **get\_assessment\_profile\_results**: Fetch the results of all or filtered compliance assessments from the Cortex platform.

[/only]

When you run the `update` command in the Cortex MCP server, new or updated tools provided by Cortex are automatically downloaded.

You also have the flexibility to create and customize your own tools to fit specific use cases and workflows. For more information, see [Create custom Cortex MCP server tools](create-custom-cortex-mcp-server-tools.md).

[only XSIAM AGENTIX]

### **Cortex MCP Server use case examples**

[/only]

[only XSIAM XDR AGENTIX]

**Note:**
The built-in tools retrieve information, but do not write to the tenant. You can create your own tools that include write actions. The examples below include both.

[/only]

[only XSIAM]

* Show me the top ten most critical cases and create a graphical representation for my manager to review.
* Give me the details for case ID 12345 and create a visual timeline.
* Isolate endpoint WIN-123 because it may be compromised.
* Retrieve full details for endpoint XXXX.
* Add a note to case 12345 saying, ‘Escalated to Tier 2 for further investigation.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

### Use case examples

[/only]

[only XDR]

* Show the ten most critical cases. Create a graph for management.
* Give details for case ID `12345`. Create a visual timeline.
* Isolate endpoint `WIN-123` because it may be compromised.
* Retrieve full details for endpoint `XXXX`.
* Add a note to case `12345`: “Escalated to Tier 2 for further investigation.”

[/only]

[only CLOUD-PM CLOUD-RT]

**Note:**
The built-in tools retrieve information, but do not write to the tenant. You can create your own tools that include write actions. The examples below include both.

* Show me the top ten most critical cases and create a graphical representation for my manager to review.
* Give me the details for case ID 12345 and create a visual timeline.
* Isolate endpoint WIN-123 because it may be compromised.
* Retrieve full details for endpoint XXXX.
* Add a note to case 12345 saying ‘Escalated to Tier 2 for further investigation.

[/only]

[only AGENTIX]

* Show me the top ten most critical cases and create a graphical representation for my manager to review.
* Give me the details for case ID 12345 and create a visual timeline.
* Add a note to case 12345 saying, ‘Escalated to Tier 2 for further investigation.

[/only]
