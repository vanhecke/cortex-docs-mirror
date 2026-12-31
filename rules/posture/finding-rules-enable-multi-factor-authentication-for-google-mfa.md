# Enable multi-factor authentication for Google (MFA)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-multi-factor-authentication-for-google-mfa

## Description

Enable multi-factor authentication (MFA) for Google accounts to enhance security by requiring additional verification. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure password expiry policy for Google Navigate to Google admin center http://admin.google.com/ Click Security > Password Management. Check Allow users to turn on 2-Step Verification. Check On under Enforcement. Click Save. Follow steps 3-4 for every organizational unit.
