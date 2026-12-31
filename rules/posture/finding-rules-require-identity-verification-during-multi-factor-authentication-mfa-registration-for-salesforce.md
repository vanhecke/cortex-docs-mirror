# Require identity verification during multi-factor authentication (MFA) registration for Salesforce
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000390
FType: Identity verification during multi-factor authentication (MFA) registration for Salesforce is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-identity-verification-during-multi-factor-authentication-mfa-registration-for-salesforce

## Description

Mandate identity verification during MFA registration in Salesforce to ensure user authenticity. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Identity, and then click Identity Verification. Make sure the field: "Require identity verification during multi-factor authentication (MFA) registration" is enabled.
