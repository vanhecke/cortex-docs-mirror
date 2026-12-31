# Block account assumption for Zendesk
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000432
FType: Account assumption for Zendesk is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-account-assumption-for-zendesk

## Description

Prevent account assumption in Zendesk to maintain account integrity and security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Admin Center, click Account in the sidebar, then select Security > Advanced. On the Account assumption tab, verify Enable account assumption is not checked. Click Save.
