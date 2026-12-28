---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-agentix
---

# Get started with MCP integration development

#### What are MCP Integrations? <a href="#uuid-de638ad8-3376-1423-923c-44fa2257e1bb_bridgehead-id235583625972503" id="uuid-de638ad8-3376-1423-923c-44fa2257e1bb_bridgehead-id235583625972503"></a>

MCP (Model Context Protocol) integrations connect Cortex Agentic AI to external MCP servers, automatically discovering and exposing their tools as agentic system actions. Unlike traditional integrations that implement specific business logic, MCP integrations are generic bridges that:

* Connect to a vendor’s MCP server endpoint.
* Authenticate using the vendor’s preferred method.
* Dynamically discover available tools at runtime.
* Execute tools on demand with user-provided arguments.

When an MCP integration is configured in Cortex:

* The `list-tools` command is executed periodically to discover available tools from the MCP server.
* Agentic actions are auto-generated for each discovered tool.
* When an agent calls one of these actions, the integration’s `call-tool` command is invoked with the tool name and parameters.

#### Integration development and existing integrations <a href="#uuid-de638ad8-3376-1423-923c-44fa2257e1bb_bridgehead-id235585344311616" id="uuid-de638ad8-3376-1423-923c-44fa2257e1bb_bridgehead-id235585344311616"></a>

If this is your first time contributing to the Cortex Platform content repository, review the [general contribution guide](https://xsoar.pan.dev/docs/contributing/contributing) first. This guide assumes you’re familiar with standard content contribution practices and the development workflow.

**Sample MCP integrations**

To understand how to structure, authenticate, and enable tool discovery for your own integrations, we recommend reviewing these official MCP content packs.

| Integtation                                                                                  | Path                      | Details                                                                                                       |
| -------------------------------------------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [GitHub MCP](https://xsoar.pan.dev/docs/reference/integrations/github-mcp)                   | `Packs/GitHubMCP`         | Learn how to map repository tools (issues, PRs, code search) to AI Actions and managing OAuth authentication. |
| [Generic MCP](https://xsoar.pan.dev/docs/reference/integrations/generic-mcp)                 | `Packs/GenericMCP`        | Understand how to create a flexible pass-through integration that connects to any standard MCP server.        |
| [Atlassian Cloud MCP](https://xsoar.pan.dev/docs/reference/integrations/atlassian-cloud-mcp) | `Packs/AtlassianCloudMCP` | Examples of connecting to multi-tool SaaS environments (Jira, Confluence) via a single MCP interface.         |
| [Cloudflare MCP](https://xsoar.pan.dev/docs/reference/integrations/cloudflare-mcp)           | `Packs/CloudFlareMCP`     | Review high-velocity telemetry and network tool integration patterns.                                         |

{% hint style="info" %}
You can also find these packs directly in the Cortex Marketplace by filtering for the MCP type. Reviewing the Integration Configuration page within the product will show you the specific parameters (URLs, Headers, and Auth) required for each.
{% endhint %}

<br>
