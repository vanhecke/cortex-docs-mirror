# Enable Single Sign-On (SSO)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CUSTOMERIO_ACCOUNT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-single-sign-on-sso

## Description

This setting enforces SSO so all organization members can authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Account Settings'. Navigate and click on 'Security'. Select Suggested Value for the 'Enable Single Sign-On (SSO)' setting.
