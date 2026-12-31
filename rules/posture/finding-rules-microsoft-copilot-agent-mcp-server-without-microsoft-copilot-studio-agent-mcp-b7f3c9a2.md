# Microsoft Copilot Agent MCP Server without Authentication
Sev: Critical
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_COPILOT_STUDIO_AGENT_MCP
FID: 180000011
FType: MCP server with no authentication detected
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/microsoft-copilot-agent-mcp-server-without-microsoft-copilot-studio-agent-mcp-b7f3c9a2

## Description

We've identified a Microsoft Copilot MCP server that currently operates without any configured authentication mechanism. This lack of authentication presents a critical vulnerability, leaving the MCP server and any data or actions it exposes vulnerable to unauthorized access, tool invocation, and data exfiltration by unauthenticated callers.

## Remediation

NA
