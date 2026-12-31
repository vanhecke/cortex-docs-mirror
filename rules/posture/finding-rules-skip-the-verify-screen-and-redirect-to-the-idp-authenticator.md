# Skip the verify screen and redirect to the IdP authenticator
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000065
FType: Skip the verify screen and redirect to the IdP authenticator is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/skip-the-verify-screen-and-redirect-to-the-idp-authenticator

## Description

This feature allows users to bypass the verification step in the Sign-in widget, and they are instead redirected to the IdP authenticator for authentication. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization (org) in all future Early Access features. You'll receive an email when your org is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and will not immediately prompt you to view or accept those limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Skip" the verification screen and redirect to the IDP authenticator to enable.
