# Dormant Microsoft Copilot Studio Agent
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: SSPM
Assets: MS_COPILOT_STUDIO_AGENT
FID: 180000003
FType: Dormant agent activity detected
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/dormant-microsoft-copilot-studio-agent-microsoft-copilot-studio-agent-307f267c

## Description

Identifies agents that have shown no activity in the last 30 days. Specifically, this indicates agents that have not engaged in any chat interactions in that period. Dormant agents can become a security liability if compromised, as their inactivity might delay detection of malicious use.
