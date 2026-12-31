# Account Assumption
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002247
FType: Account Assumption is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/account-assumption

## Description

Allows or blocks agents from assuming other user identities. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced → Account Assumption. Locate the setting labeled 'Allow account assumption'. Uncheck the box to disable this feature. Click Save to enforce the restriction.
