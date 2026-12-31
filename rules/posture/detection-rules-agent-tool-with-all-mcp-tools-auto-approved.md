# Agent Tool with All MCP Tools Auto-Approved
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: ANTHROPIC_AGENT_TOOL
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-tool-with-all-mcp-tools-auto-approved

## Description

We've identified an agent tool that is auto-approving all MCP server tools. A blanket default policy grants every tool the server exposes, including tools added later; without individual approval, a third party may introduce a tool that the agent executes without review.

## Remediation

Remediation Instructions: Navigate to the Anthropic Console agents page. Select the agent that owns the tool. Open the tool configuration and locate the MCP server entry. Disable the toolset-wide default that enables every tool the server exposes, including tools added later. Add an explicit entry for each tool the agent requires and set the permission policy on each one. Save and deploy the updated agent and tool configuration.
