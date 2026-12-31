# Block admins to set passwords for Zendesk
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000431
FType: Admins to set passwords for Zendesk is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-admins-to-set-passwords-for-zendesk

## Description

Restrict administrators from setting passwords in Zendesk to ensure secure and user-driven password management. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To let administrators set passwords for users In Admin Center, click Account in the sidebar, then select Security > Advanced. On the Passwords tab, verify Enable admins to set passwords is not selected. You must be the account owner to see this setting. Click Save.
