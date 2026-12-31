# Agent with Malicious System Prompt
Sev: Critical
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: ANTHROPIC_AGENT; ATLASSIAN_ROVO_AGENT; BOX_AGENT; CHATGPT_AGENT; GEMINI_ENTERPRISE_AGENT; GLEAN_AGENT; MICROSOFT_AGENT365_AGENT; MS_COPILOT_STUDIO_AGENT; SERVICENOW_AI_STUDIO_AGENT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-with-malicious-system-prompt

## Description

We've identified agents whose system prompts contain potentially malicious instructions. System prompts define the agent's core behavior and boundaries; injecting malicious directives at this level can cause the agent to exfiltrate data, bypass safety controls, or perform unauthorized actions on behalf of users. This represents a high-severity risk as the compromise is embedded in the agent's foundational configuration.

## Remediation

Remediation Instructions: Navigate to the agent's management page. Select the agent. Review the system prompt for any malicious or unauthorized instructions. Remove or replace any malicious content in the system prompt. Save and publish the updated agent configuration.
