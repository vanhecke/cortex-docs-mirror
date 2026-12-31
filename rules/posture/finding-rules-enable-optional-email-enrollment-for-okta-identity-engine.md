# Enable optional email enrollment for Okta Identity Engine
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000060
FType: Optional email enrollment for Okta Identity Engine is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-optional-email-enrollment-for-okta-identity-engine

## Description

This feature gives you and your end-users more control over the email authenticator. You can choose whether to auto-enroll a user's email as an authenticator or reset their email authenticator from the Admin Console. End users can also manage the enrollment of the email authenticator from their End-User Dashboard. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they do not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Enable optional email enrollment" for Okta Identity Engine to enable.
