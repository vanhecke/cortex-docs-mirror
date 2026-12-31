# ChatGPT Enterprise Agent with Legacy Authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CHATGPT_AGENT_TOOL
FID: 180000004
FType: Agent Tool uses legacy authentication
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/chatgpt-enterprise-agent-with-legacy-authentication-chatgpt-agent-tool-5c034ecd

## Description

We've detected a ChatGPT Enterprise agent that uses legacy authentication (HTTP Basic Auth) for its custom action tools. Legacy authentication methods lack modern security controls such as token expiration, scoped permissions, and multi-factor authentication, making the agent vulnerable to credential theft and unauthorized access.

## Remediation

NA
