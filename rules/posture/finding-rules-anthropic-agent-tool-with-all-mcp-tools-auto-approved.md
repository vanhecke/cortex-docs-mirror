# Anthropic Agent Tool with All MCP Tools Auto-Approved

ID: posture/finding-rules-anthropic-agent-tool-with-all-mcp-tools-auto-approved
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified an agent tool that is auto-approving all MCP server tools. A blanket default policy grants every tool the server exposes, including tools added later; without individual approval, a third party may introduce a tool that the agent executes without review.

## Response

NA
