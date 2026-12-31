# Agent Tool with Legacy Authentication
Sev: Medium
Type: Detection
Cat: POSTURE
Module: SSPM
Assets: CHATGPT_AGENT_TOOL
FID: 180000004
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-tool-with-legacy-authentication-chatgpt-agent-tool-307f267c-3a53-4ddd-8ca2-000000000001

## Description

Identifies an agent tool that uses legacy authentication (HTTP Basic Auth) for its custom action tools. Legacy authentication methods lack modern security controls such as token expiration, scoped permissions, and multi-factor authentication, making the agent vulnerable to credential theft and unauthorized access.

## Remediation

Manual steps: ChatGPT Agent Tool - Upgrade to OAuth 2.0 authentication on agent actions: Navigate to the ChatGPT Enterprise admin console. Select the Custom GPT agent that contains the tool {entity}. Click on the action configuration for tool {entity}. In the Authentication section, change the authentication type from HTTP Basic to OAuth 2.0. Configure the OAuth 2.0 client credentials, authorization URL, and token URL as required by the external service. Click Save to apply the changes and publish the updated GPT.
