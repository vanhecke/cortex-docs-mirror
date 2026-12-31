# Client-based rate limiting
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000052
FType: Client-based rate limiting protection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/client-based-rate-limiting

## Description

To protect the service for all customers, Okta APIs are subject to rate limits, which mitigate denial-of-service attacks and abusive actions, such as rapidly updating configurations, aggressive polling, and excessive API calls. Recommended Value: Should be equal to [ ENFORCE ]

## Remediation

Remediation Instructions: From the Admin Console, select Reports > Rate Limits. Select "Enforce" and log per-client to enable client-based rate limiting. Select log per client to enable the client-based rate limit in preview mode. In log per client mode, the rate limit is based on the org-wide rate limit values; however, client-specific rate limit error information is logged as system log events. By analyzing these system log events, you can determine whether the client-based rate limit is effective for you. Select do nothing to disable the client-based rate limit. Click on "Save".
