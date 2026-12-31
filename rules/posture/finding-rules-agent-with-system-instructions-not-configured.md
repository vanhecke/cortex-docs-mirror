# Agent With System Instructions Not Configured
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AZURE_AI_FOUNDRY_AGENT
Clouds: AZURE
FID: 110000022
FType: Agent with system instructions not configured found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/agent-with-system-instructions-not-configured

## Description

This Azure AI Foundry Agent does not have system instructions configured. System instructions define the agent's behavior, boundaries, and guardrails. Without them, the agent may produce unintended outputs or leak sensitive information from its underlying model or connected data sources.
