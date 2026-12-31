# Passkeys Autofill
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000068
FType: Passkeys Autofill is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/passkeys-autofill

## Description

Enables seamless, passwordless sign-ins by allowing users to automatically fill and authenticate with discoverable credentials. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future early access features. You'll receive an email when your organization is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes early access features with known limitations and won't immediately prompt you to view or accept those limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependency or restriction. Click on the toggle button next to Passkeys Autofill to enable.
