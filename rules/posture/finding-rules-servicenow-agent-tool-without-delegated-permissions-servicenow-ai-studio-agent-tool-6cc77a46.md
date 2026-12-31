# ServiceNow Agent Tool without Delegated Permissions
Sev: Critical
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_AI_STUDIO_AGENT_TOOL
FID: 180000007
FType: Agent tool without delegated permissions detected
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/servicenow-agent-tool-without-delegated-permissions-servicenow-ai-studio-agent-tool-6cc77a46

## Description

We've detected an agent tool that is operating without delegated authentication. This configuration means the tool runs as the system user instead of the end user, potentially granting users indirect access to resources they would not normally be authorized to access.

## Remediation

NA
