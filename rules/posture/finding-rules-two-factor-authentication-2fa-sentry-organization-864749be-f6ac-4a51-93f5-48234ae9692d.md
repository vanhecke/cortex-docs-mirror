# Two-factor Authentication (2FA)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/two-factor-authentication-2fa-sentry-organization-864749be-f6ac-4a51-93f5-48234ae9692d

## Description

[shared B0259]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Security & Privacy' under the organization. Navigate to 'Require two-Factor Authentication' under Security & Privacy. Toggle 'Require two-factor Authentication (2FA)' button to the suggested value. Click on Confirm.
