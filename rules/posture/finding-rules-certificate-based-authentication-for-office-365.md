# Certificate-based Authentication for Office 365
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000058
FType: Certificate-based Authentication for Office 365 is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/certificate-based-authentication-for-office-365

## Description

Certificate-based authentication for Office 365 allows users to securely authenticate to their hybrid or pure Azure AD-joined devices using a smart card, providing a unified, single sign-on (SSO) experience across all supported Microsoft applications. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they do not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Certificate-based Authentication for Office 365 to enable.
