# Enable Single Sing On (SSO) for Atlassian
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-single-sing-on-sso-for-atlassian

## Description

Enable Single Sign-On (SSO) to allow users to access multiple applications with a single set of login credentials, enhancing convenience and security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Copy details from your identity provider to your Atlassian organization Go to admin.atlassian.com. Select your organization if you have more than one. Select Security > Identity providers. Select your identity provider Directory. Select Set up SAML single sign-on. Add SAML details. Save SAML configuration.
