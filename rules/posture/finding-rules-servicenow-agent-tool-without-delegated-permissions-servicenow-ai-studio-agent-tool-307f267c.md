# ServiceNow Agent Tool without Delegated Permissions
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: SSPM
Assets: SERVICENOW_AI_STUDIO_AGENT_TOOL
FID: 180000007
FType: Agent tool without delegated permissions detected
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/servicenow-agent-tool-without-delegated-permissions-servicenow-ai-studio-agent-tool-307f267c

## Description

Identifies an agent tool that is operating without delegated authentication. This configuration means the tool runs as the system user instead of the end user, potentially granting users indirect access to resources they would not normally be authorized to access.
