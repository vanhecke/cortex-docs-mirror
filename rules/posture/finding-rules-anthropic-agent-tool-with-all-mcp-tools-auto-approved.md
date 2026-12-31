# Anthropic Agent Tool with All MCP Tools Auto-Approved
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ANTHROPIC_AGENT_TOOL
FID: 180000016
FType: Agent is configured to auto-approve all tools from an MCP server
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anthropic-agent-tool-with-all-mcp-tools-auto-approved

## Description

We've identified an agent tool that is auto-approving all MCP server tools. A blanket default policy grants every tool the server exposes, including tools added later; without individual approval, a third party may introduce a tool that the agent executes without review.

## Remediation

NA
