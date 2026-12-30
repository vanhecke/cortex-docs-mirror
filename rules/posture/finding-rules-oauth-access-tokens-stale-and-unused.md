# OAuth Access Tokens - stale and unused

ID: posture/finding-rules-oauth-access-tokens-stale-and-unused
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Access tokens allow external apps to access Zendesk APIs. Tokens without expiration and unused ones pose a security risk. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to Zendesk Admin Center. Go to Apps and integrations → APIs → OAuth clients. Review all access tokens under the 'Tokens' section. Revoke any unused or stale tokens.
