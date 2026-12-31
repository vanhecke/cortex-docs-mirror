# Salesforce AgentForce Agent without Data Masking
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_AGENTFORCE_AGENT
FID: 180000014
FType: Agent data masking is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/salesforce-agentforce-agent-without-data-masking

## Description

We've identified an agent that does not have data masking enabled. Data masking prevents sensitive information such as PII, credentials, or confidential data from being exposed in agent responses or logs. Without data masking, the agent may inadvertently leak sensitive data to unauthorized users or external systems.

## Remediation

NA
