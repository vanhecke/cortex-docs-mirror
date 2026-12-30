# Dormant agent

ID: posture/detection-rules-dormant-agent-650ce22b-978e-45d2-a212-2d2dee70d604
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified agents that have shown no activity in last 30 days. Specifically, this indicates agents that have not engaged in any chat interactions within the last month. Dormant agents can become a security liability if compromised, as their inactivity might delay detection of malicious use.

## Response

Remediation Instructions: Review the agent to determine if it is still needed. If the agent is no longer required, navigate to the agent's management page and delete the agent. If the agent is still needed, investigate why it has been inactive and restore its intended functionality. Establish a periodic review process to identify and decommission dormant agents to reduce the attack surface.
