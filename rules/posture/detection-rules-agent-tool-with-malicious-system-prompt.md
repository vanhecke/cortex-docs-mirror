# Agent Tool with Malicious System Prompt

ID: posture/detection-rules-agent-tool-with-malicious-system-prompt
Severity: Critical
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified agent tools whose system prompts contain potentially malicious instructions. System prompts define the tool's core behavior and boundaries; injecting malicious directives at this level can cause the tool to exfiltrate data, bypass safety controls, or perform unauthorized actions on behalf of users. This represents a high-severity risk as the compromise is embedded in the tool's foundational configuration.

## Response

Remediation Instructions: Navigate to the agent's management page. Select the tool. Review the system prompt for any malicious or unauthorized instructions. Remove or replace any malicious content in the system prompt. Save and publish the updated tool configuration.
