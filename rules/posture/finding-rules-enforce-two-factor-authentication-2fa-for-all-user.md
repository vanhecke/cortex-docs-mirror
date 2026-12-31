# Enforce two-factor authentication (2FA) for all user
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-two-factor-authentication-2fa-for-all-user

## Description

[shared B0259]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Password policy: Enforce two-factor authentication (2FA) for all user' section. Toggle the 'Password policy: Enforce two-factor authentication (2FA) for all user' to the suggested value.
