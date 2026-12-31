# Agent Tool with Malicious System Prompt
Sev: Critical
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: ANTHROPIC_AGENT_TOOL; ATLASSIAN_ROVO_AGENT_TOOL; BOX_AGENT_TOOL; CHATGPT_AGENT_TOOL; MS_COPILOT_STUDIO_AGENT_TOOL; SERVICENOW_AI_STUDIO_AGENT_TOOL
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-tool-with-malicious-system-prompt

## Description

We've identified agent tools whose system prompts contain potentially malicious instructions. System prompts define the tool's core behavior and boundaries; injecting malicious directives at this level can cause the tool to exfiltrate data, bypass safety controls, or perform unauthorized actions on behalf of users. This represents a high-severity risk as the compromise is embedded in the tool's foundational configuration.

## Remediation

Remediation Instructions: Navigate to the agent's management page. Select the tool. Review the system prompt for any malicious or unauthorized instructions. Remove or replace any malicious content in the system prompt. Save and publish the updated tool configuration.
