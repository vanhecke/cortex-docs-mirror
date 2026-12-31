# Glean Agent MCP Server without Authentication
Sev: Critical
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: GLEAN_AGENT_MCP
FID: 180000011
FType: MCP server with no authentication detected
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/glean-agent-mcp-server-without-authentication-glean-agent-mcp-eab141c3

## Description

We've identified an MCP server that operates without any authentication mechanism configured. Without authentication, the MCP server and any tools or data it exposes are vulnerable to unauthorized invocation, tool abuse, and data exfiltration by unauthenticated callers. Configuring a modern authentication mechanism (OAuth 2.0, API key, or bearer token) establishes the baseline access control required for safe MCP server operation.

## Remediation

NA
