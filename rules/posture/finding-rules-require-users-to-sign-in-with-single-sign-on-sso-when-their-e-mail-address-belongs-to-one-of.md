# Require users to sign in with single sign-on (SSO) when their e-mail address belongs to one of the domains
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-users-to-sign-in-with-single-sign-on-sso-when-their-e-mail-address-belongs-to-one-of

## Description

Whether to require users to sign in with single sign-on (SSO) if their e-mail address belongs to one of the domains. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to the Advanced Tab. Open SSO Profile. Ensure Required users to Sign in Via SSO.
