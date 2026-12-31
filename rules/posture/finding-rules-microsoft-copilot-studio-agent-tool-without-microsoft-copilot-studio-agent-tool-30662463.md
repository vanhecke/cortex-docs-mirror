# Microsoft Copilot Studio Agent Tool without Delegated Permissions
Sev: Critical
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MS_COPILOT_STUDIO_AGENT_TOOL
FID: 180000007
FType: Agent tool without delegated permissions detected
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/microsoft-copilot-studio-agent-tool-without-microsoft-copilot-studio-agent-tool-30662463

## Description

We've detected an agent tool that is operating without delegated authentication. This configuration means the tool uses maker credentials instead of end-user credentials, potentially granting users indirect access to resources they would not normally be authorized to access.

## Remediation

NA
