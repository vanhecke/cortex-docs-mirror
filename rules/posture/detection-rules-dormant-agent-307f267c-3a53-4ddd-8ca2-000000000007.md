# Dormant Agent

ID: posture/detection-rules-dormant-agent-307f267c-3a53-4ddd-8ca2-000000000007
Severity: Low
Type: Detection
MITRE: T1078 (T1078) (T1078)
Tactics: TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies agents that have shown no activity in the last 30 days. Specifically, this indicates agents that have not engaged in any chat interactions in that period. Dormant agents can become a security liability if compromised, as their inactivity might delay detection of malicious use.

## Response

Manual steps: Microsoft Copilot Studio Agent - Review the dormant agent and decommission it if it is no longer needed: Review the agent {entity} to determine if it is still needed. If the agent is no longer required, navigate to the agent's management page and delete the agent. If the agent is still needed, investigate why it has been inactive and restore its intended functionality. Establish a periodic review process to identify and decommission dormant agents to reduce the attack surface. ServiceNow AI Studio Agent - Review the dormant agent and decommission it if it is no longer needed: Review the agent {entity} to determine if it is still needed. If the agent is no longer required, navigate to the agent's management page and delete the agent. If the agent is still needed, investigate why it has been inactive and restore its intended functionality. Establish a periodic review process to identify and decommission dormant agents to reduce the attack surface. Anthropic Agent - Review the dormant agent and decommission it if it is no longer needed: Review the agent {entity} to determine if it is still needed. If the agent is no longer required, navigate to the agent's management page and delete the agent. If the agent is still needed, investigate why it has been inactive and restore its intended functionality. Establish a periodic review process to identify and decommission dormant agents to reduce the attack surface.
