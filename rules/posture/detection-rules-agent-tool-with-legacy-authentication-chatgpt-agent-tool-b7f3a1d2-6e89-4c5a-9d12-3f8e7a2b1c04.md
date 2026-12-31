# Agent Tool with Legacy Authentication
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: CHATGPT_AGENT_TOOL
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-tool-with-legacy-authentication-chatgpt-agent-tool-b7f3a1d2-6e89-4c5a-9d12-3f8e7a2b1c04

## Description

We've detected an agent tool that uses legacy authentication (HTTP Basic Auth) for its custom action tools. Legacy authentication methods lack modern security controls such as token expiration, scoped permissions, and multi-factor authentication, making the agent vulnerable to credential theft and unauthorized access.

## Remediation

Remediation Instructions: Navigate to the agent tool's management page. Select the agent that contains the affected tool. Open the action configuration for the tool using legacy authentication. Change the authentication type from legacy authentication (e.g. HTTP Basic Auth) to a modern method such as OAuth 2.0. Configure the required client credentials and authorization/token endpoints for the external service. Save and publish the updated tool configuration.
