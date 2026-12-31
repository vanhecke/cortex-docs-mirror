# Post-authentication Keep Me Signed In
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000066
FType: Post-authentication Keep Me Signed In is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/post-authentication-keep-me-signed-in

## Description

Enable configuration of the "Keep me signed in" post-authentication dialog within authentication policy and branding. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization (org) in all future Early Access features. You'll receive an email when your org is auto-enrolled in an EA feature or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they don't immediately prompt you to view or accept them. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Post-authentication Keep Me Signed In" to enable.
