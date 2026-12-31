# MCP Server without Authentication
Sev: Medium
Type: Detection
Cat: POSTURE
Module: SSPM
Assets: GLEAN_AGENT_MCP; MICROSOFT_COPILOT_STUDIO_AGENT_MCP
FID: 180000011
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/mcp-server-without-authentication-307f267c-3a53-4ddd-8ca2-000000000008

## Description

Identifies MCP servers that currently operate without any configured authentication mechanism. This lack of authentication presents a security risk, leaving the MCP server and any data or actions it exposes vulnerable to unauthorized access, tool invocation, and data exfiltration by unauthenticated callers.

## Remediation

Manual steps: Glean Agent MCP - Enable authentication on MCP server: Navigate to the Glean admin console and open the Agents section. Select the MCP server {entity}. Open the MCP server's configuration and locate the Authentication settings. Enable an authentication mechanism (e.g. OAuth 2.0, API key, or bearer token) for the MCP server. Save and publish the updated MCP server configuration. Microsoft Copilot Studio Agent MCP - Enable authentication on the MCP server and update its Copilot Studio connection: Enable an authentication mechanism (e.g. OAuth 2.0 or API key) on the MCP server {entity} so it no longer accepts unauthenticated requests. In Microsoft Copilot Studio, update the connection that consumes this MCP server so it provides the credentials required by the now-authenticated server. Save and publish the updated agent, then verify it can still reach the MCP server over the authenticated connection.
