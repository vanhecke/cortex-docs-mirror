# MCP Server without Authentication
Sev: Critical
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: GLEAN_AGENT_MCP; MICROSOFT_COPILOT_STUDIO_AGENT_MCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/mcp-server-without-authentication-e9a7243c-d2a6-45a5-bb45-97d21d8e3e9f

## Description

We've identified MCP servers that currently operate without any configured authentication mechanism. This lack of authentication presents a critical vulnerability, leaving the MCP server and any data or actions it exposes vulnerable to unauthorized access, tool invocation, and data exfiltration by unauthenticated callers.

## Remediation

Remediation Instructions: Identify the affected MCP server and the platform it is integrated with. Enable an authentication mechanism (e.g. OAuth 2.0, API key, or bearer token) on the MCP server so it no longer accepts unauthenticated requests. Update the connection or connector that consumes this MCP server so it provides the required credentials. Save and publish the updated configuration, then verify the integration can still reach the MCP server over the authenticated connection.
