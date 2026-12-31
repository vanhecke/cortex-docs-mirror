# Allow API Token Access
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002254
FType: Allow API Token Access is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-api-token-access

## Description

Enables API authentication via tokens rather than user passwords, improving security for integrations and automation. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Apps and Integrations → APIs → Zendesk API → API Configuration. Locate 'Allow API token access' setting. Enable the checkbox to allow token-based API authentication. Navigate to 'API tokens' and review active tokens. Revoke unused or unknown tokens. Generate unique, identifiable tokens per integration or user. Regularly review token usage and rotate tokens periodically.
