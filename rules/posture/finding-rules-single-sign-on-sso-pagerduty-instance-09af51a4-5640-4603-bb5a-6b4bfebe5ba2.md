# Single Sign-On (SSO)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: PAGERDUTY_INSTANCE
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-sso-pagerduty-instance-09af51a4-5640-4603-bb5a-6b4bfebe5ba2

## Description

This setting allows to select the login authentication method. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' icon at the top right corner. Click on the 'Account Settings' option. Click on the 'Single Sign On' tab. Select the suggested value for the 'Login authentication' methods. Click on the 'Save Changes' button.
