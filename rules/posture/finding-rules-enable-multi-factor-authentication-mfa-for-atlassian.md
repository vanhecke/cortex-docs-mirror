# Enable multi-factor authentication (MFA) for Atlassian
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-multi-factor-authentication-mfa-for-atlassian

## Description

Enable multi-factor authentication (MFA) to add an extra layer of security by requiring additional verification beyond just a password. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To require two-step verification from an authentication policy: Go to admin.atlassian.com. Select your organization if you have more than one. Select Security > Authentication policies. Select Edit for the policy you want to modify. On the Settings page, select Mandatory for "Two-step verification". All policies must be configured this way to comply.
