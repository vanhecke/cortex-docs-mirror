# Agent with Malicious Chat Content
Sev: Critical
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: ANTHROPIC_AGENT; SERVICENOW_AI_STUDIO_AGENT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-with-malicious-chat-content

## Description

We've detected malicious prompt injection attempts within agent chat interactions. Attackers may embed adversarial instructions in user messages or external content ingested by the agent, attempting to override the agent's intended behavior, extract sensitive information, or manipulate the agent into performing unauthorized actions. This indicates active exploitation attempts targeting the agent's runtime conversation context.

## Remediation

NA
