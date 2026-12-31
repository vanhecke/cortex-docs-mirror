# Select user’s login methods: Password/google
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000228
FType: Password/google is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/select-user-s-login-methods-password-google

## Description

Select user’s login methods: Password/google. Recommended Value: Should be equal to [ google_oidc ]

## Remediation

Remediation Instructions: Go to Users in Profile. Click on the specific User you want to update. Change the login method by changing the toggle.
