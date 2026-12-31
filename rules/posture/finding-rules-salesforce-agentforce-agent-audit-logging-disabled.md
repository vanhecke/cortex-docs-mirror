# Salesforce AgentForce Agent Audit Logging Disabled
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_AGENTFORCE_AGENT
FID: 180000013
FType: Agent audit logging is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/salesforce-agentforce-agent-audit-logging-disabled

## Description

We've identified an agent that does not have audit logging enabled. Audit logging is essential for tracking agent activity, detecting anomalous behavior, and supporting incident response. Without it, there is no record of what actions the agent performed, making it difficult to investigate security incidents or ensure compliance.

## Remediation

NA
