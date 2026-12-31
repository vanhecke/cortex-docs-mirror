# Enable single sign on for Github (SSO)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-single-sign-on-for-github-sso

## Description

Enable Single Sign-On (SSO) for GitHub to streamline user access with a single set of credentials. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: On GitHub Enterprise organization page- Go to Settings > Organization security Select Enable SAML authentication Fill the fields with the values found in the Admin Portal
