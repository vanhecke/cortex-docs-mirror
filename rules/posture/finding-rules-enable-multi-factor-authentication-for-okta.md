# Enable multi-factor authentication for Okta
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-multi-factor-authentication-for-okta

## Description

Enable multi-factor authentication (MFA) for Okta accounts to add an additional layer of security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Okta's dashboard - Go to Security > Multifactor panel. Go to "Factor Enrollment" and select "Add Multifactor Policy". Note: In order to comply, you must configure default policies as "required" ("optional" is not sufficient).
