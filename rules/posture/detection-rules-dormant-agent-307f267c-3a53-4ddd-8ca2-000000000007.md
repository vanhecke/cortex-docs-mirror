# Dormant Agent
Sev: Low
Type: Detection
Cat: POSTURE
Module: SSPM
Assets: ANTHROPIC_AGENT; MS_COPILOT_STUDIO_AGENT; SERVICENOW_AI_STUDIO_AGENT
FID: 180000003
GenFinding: yes
Tactic: TA0003 (TA0003)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/dormant-agent-307f267c-3a53-4ddd-8ca2-000000000007

## Description

Identifies agents that have shown no activity in the last 30 days. Specifically, this indicates agents that have not engaged in any chat interactions in that period. Dormant agents can become a security liability if compromised, as their inactivity might delay detection of malicious use.

## Remediation

Manual steps: Microsoft Copilot Studio Agent - Review the dormant agent and decommission it if it is no longer needed: Review the agent {entity} to determine if it is still needed. If the agent is no longer required, navigate to the agent's management page and delete the agent. If the agent is still needed, investigate why it has been inactive and restore its intended functionality. Establish a periodic review process to identify and decommission dormant agents to reduce the attack surface. ServiceNow AI Studio Agent - Review the dormant agent and decommission it if it is no longer needed: Review the agent {entity} to determine if it is still needed. If the agent is no longer required, navigate to the agent's management page and delete the agent. If the agent is still needed, investigate why it has been inactive and restore its intended functionality. Establish a periodic review process to identify and decommission dormant agents to reduce the attack surface. Anthropic Agent - Review the dormant agent and decommission it if it is no longer needed: Review the agent {entity} to determine if it is still needed. If the agent is no longer required, navigate to the agent's management page and delete the agent. If the agent is still needed, investigate why it has been inactive and restore its intended functionality. Establish a periodic review process to identify and decommission dormant agents to reduce the attack surface.
