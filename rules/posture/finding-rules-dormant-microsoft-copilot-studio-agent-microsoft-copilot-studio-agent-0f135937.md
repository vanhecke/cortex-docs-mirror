# Dormant Microsoft Copilot Studio Agent
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MS_COPILOT_STUDIO_AGENT
FID: 180000003
FType: Dormant agent activity detected
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/dormant-microsoft-copilot-studio-agent-microsoft-copilot-studio-agent-0f135937

## Description

We've identified agents that have shown no activity in last 30 days. Specifically, this indicates agents that have not engaged in any chat interactions within the last month. Dormant agents can become a security liability if compromised, as their inactivity might delay detection of malicious use.

## Remediation

NA
