# Agent Audit Logging Disabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_AGENTFORCE_AGENT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-audit-logging-disabled

## Description

We've identified an agent that does not have audit logging enabled. Audit logging is essential for tracking agent activity, detecting anomalous behavior, and supporting incident response. Without it, there is no record of what actions the agent performed, making it difficult to investigate security incidents or ensure compliance.

## Remediation

Remediation Instructions: Log in to your Salesforce org as an administrator. Navigate to Setup by clicking the gear icon in the top-right corner. In the Quick Find box, search for 'Event Monitoring' and select 'Event Monitoring Settings'. Ensure that Einstein Activity Capture and Agent Interaction event types are enabled for logging. In the Quick Find box, search for 'Agents' and select 'Agents' under the Einstein section. Select the affected agent from the list. In the agent's configuration, locate the 'Audit & Logging' section and enable 'Audit Logging'. Click Save to apply the changes. Verify that agent interactions are now being captured in the Event Log Files.
