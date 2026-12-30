# Agent Audit Logging Disabled

ID: posture/detection-rules-agent-audit-logging-disabled
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified an agent that does not have audit logging enabled. Audit logging is essential for tracking agent activity, detecting anomalous behavior, and supporting incident response. Without it, there is no record of what actions the agent performed, making it difficult to investigate security incidents or ensure compliance.

## Response

Remediation Instructions: Log in to your Salesforce org as an administrator. Navigate to Setup by clicking the gear icon in the top-right corner. In the Quick Find box, search for 'Event Monitoring' and select 'Event Monitoring Settings'. Ensure that Einstein Activity Capture and Agent Interaction event types are enabled for logging. In the Quick Find box, search for 'Agents' and select 'Agents' under the Einstein section. Select the affected agent from the list. In the agent's configuration, locate the 'Audit & Logging' section and enable 'Audit Logging'. Click Save to apply the changes. Verify that agent interactions are now being captured in the Event Log Files.
