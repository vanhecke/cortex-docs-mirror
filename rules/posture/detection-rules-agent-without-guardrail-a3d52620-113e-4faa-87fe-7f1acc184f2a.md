# Agent without Guardrail
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: ANTHROPIC_AGENT; ATLASSIAN_ROVO_AGENT; BOX_AGENT; CHATGPT_AGENT; GEMINI_ENTERPRISE_AGENT; GLEAN_AGENT; MICROSOFT_AGENT365_AGENT; MS_COPILOT_STUDIO_AGENT; SALESFORCE_AGENTFORCE_AGENT; SERVICENOW_AI_STUDIO_AGENT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-without-guardrail-a3d52620-113e-4faa-87fe-7f1acc184f2a

## Description

We've identified agents that are operating without any guardrail configuration. Guardrails are platform-specific safety mechanisms — such as system instructions, topic restrictions, content filters, or role definitions — that constrain agent behavior. Without guardrails, agents may produce harmful, biased, or policy-violating outputs and are more susceptible to prompt injection and misuse.

## Remediation

Remediation Instructions: Navigate to the agent's management page. Select the affected agent. Locate the platform-specific field used to define agent behavior (e.g., Instructions, System Prompt, Role, or Description). Add explicit behavioral boundaries, topic restrictions, and safety instructions to define the agent's guardrail. Save and publish the updated agent configuration.
