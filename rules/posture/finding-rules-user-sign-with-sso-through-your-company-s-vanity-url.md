# User sign with SSO through your company's vanity URL
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002324
FType: User sign with SSO through your company's vanity URL is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-sign-with-sso-through-your-company-s-vanity-url

## Description

Whether to allow users to sign in with single sign-on (SSO). If enabling this, configure your account's SSO settings. This lets users sign in with SSO through your company's vanity URL. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to the Account Management. Open Account Profile. Scroll Down to Vanity URL. Update Vanity URL. Enable SSO accross your account.
