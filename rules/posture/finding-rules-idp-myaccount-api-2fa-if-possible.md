# IDP MyAccount API 2FA If Possible
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000074
FType: IDP MyAccount API 2FA If Possible is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idp-myaccount-api-2fa-if-possible

## Description

The MyAccount API feature provides admins and app developers the ability to support the constraint urn:okta:loa:2fa:any:ifpossible in the acr_values parameter. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for use based on your subscription are listed. Select whether you want to auto-enroll your org in all future Early Access features. You'll receive an email when your org is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they do not immediately prompt you to view or accept these limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to IDP - MyAccount API 2FA if possible, to enable.
