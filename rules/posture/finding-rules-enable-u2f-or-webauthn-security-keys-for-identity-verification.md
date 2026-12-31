# Enable U2F or WebAuthn Security Keys for Identity Verification
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000177
FType: U2F or WebAuthn Security Keys for Identity Verification is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-u2f-or-webauthn-security-keys-for-identity-verification

## Description

If enabled (true), users can use a physical U2F-compatible security key for multi-factor authentication (MFA) and identity verification. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Identity Verification' in the quick find box and go to it. Select Let users verify their identity with a physical security key (U2F or WebAuthn). From the Setup page search 'Identity Verification' in the quick find box and go to it.
