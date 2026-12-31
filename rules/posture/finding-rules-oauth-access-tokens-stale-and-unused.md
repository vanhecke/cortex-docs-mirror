# OAuth Access Tokens - stale and unused
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002270
FType: OAuth Access Tokens - stale and unused is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/oauth-access-tokens-stale-and-unused

## Description

Access tokens allow external apps to access Zendesk APIs. Tokens without expiration and unused ones pose a security risk. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to Zendesk Admin Center. Go to Apps and integrations → APIs → OAuth clients. Review all access tokens under the 'Tokens' section. Revoke any unused or stale tokens.
