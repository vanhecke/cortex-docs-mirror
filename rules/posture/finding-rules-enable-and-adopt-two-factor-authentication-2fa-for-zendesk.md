# Enable and adopt two-factor authentication (2FA) for Zendesk
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000437
FType: And adopt two-factor authentication (2FA) for Zendesk is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-and-adopt-two-factor-authentication-2fa-for-zendesk

## Description

Enable and enforce two-factor authentication (2FA) for Zendesk to increase account security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To require two-factor authentication In Admin Center, click Account in the sidebar, then select Security > Advanced. On the Authentication tab, select Require two-factor authentication. Click Save.
