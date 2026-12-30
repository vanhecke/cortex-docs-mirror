# Glean Agent MCP Server without Authentication

ID: posture/finding-rules-glean-agent-mcp-server-without-authentication-glean-agent-mcp-eab141c3
Severity: Critical
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified an MCP server that operates without any authentication mechanism configured. Without authentication, the MCP server and any tools or data it exposes are vulnerable to unauthorized invocation, tool abuse, and data exfiltration by unauthenticated callers. Configuring a modern authentication mechanism (OAuth 2.0, API key, or bearer token) establishes the baseline access control required for safe MCP server operation.

## Response

NA
