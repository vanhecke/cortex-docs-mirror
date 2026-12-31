# Enable multi-factor authentication for Github (MFA)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-multi-factor-authentication-for-github-mfa

## Description

Enable multi-factor authentication (MFA) for GitHub accounts to add an extra layer of security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Security > Authentication security. Check "Require two-factor authentication" option.
