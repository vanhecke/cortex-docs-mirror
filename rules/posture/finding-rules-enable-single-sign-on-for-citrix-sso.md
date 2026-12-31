# Enable Single Sign on for Citrix (SSO)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-single-sign-on-for-citrix-sso

## Description

Enable Single Sign-On (SSO) for Citrix to allow users to access Citrix services with a single set of login credentials, enhancing user convenience and security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Login & Security Policy". In "Single sign-on / SAML 2.0 Configuration" set the option on.
