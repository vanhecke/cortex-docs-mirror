# Agent Tool without Delegated Permissions
Sev: Critical
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MS_COPILOT_STUDIO_AGENT_TOOL; SERVICENOW_AI_STUDIO_AGENT_TOOL
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-tool-without-delegated-permissions-82b4e0f9-3174-42bf-a5cc-26851611b079

## Description

We've detected an agent tool that is operating without delegated authentication. This configuration means the tool does not run with the end-user credentials, potentially granting users indirect access to resources they would not normally be authorized to access.

## Remediation

Remediation Instructions: Navigate to the agent tool's management page. Open the affected agent tool. Change the tool's execution identity to run with the end-user's delegated credentials instead of a system or service account. Save and publish the updated tool configuration.
