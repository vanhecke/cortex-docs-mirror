# ChatGPT Enterprise Agent with Legacy Authentication

ID: posture/finding-rules-chatgpt-enterprise-agent-with-legacy-authentication-chatgpt-agent-tool-307f267c
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies a ChatGPT Enterprise agent that uses legacy authentication (HTTP Basic Auth) for its custom action tools. Legacy authentication methods lack modern security controls such as token expiration, scoped permissions, and multi-factor authentication, making the agent vulnerable to credential theft and unauthorized access.
