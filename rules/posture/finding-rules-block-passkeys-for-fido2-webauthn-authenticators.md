# Block passkeys for FIDO2 (WebAuthn) Authenticators
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000062
FType: Passkeys for FIDO2 (WebAuthn) Authenticators is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-passkeys-for-fido2-webauthn-authenticators

## Description

Syncable passkeys are FIDO credentials that are backed up and synchronized across devices; this block is a best-effort implementation that is dependent on browser and OS configuration. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and don't immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Block passkeys" for FIDO2 (WebAuthn) Authenticators to enable.
