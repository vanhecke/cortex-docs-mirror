# Multiple Identifiers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000075
FType: Multiple Identifiers is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/multiple-identifiers

## Description

In the profile enrollment policy, admins can configure user identifiers or user profile attributes, which can be used to identify an end user. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization (org) in all future Early Access features. You'll receive an email when your org is auto-enrolled in an EA feature, or if auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and won't immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Multiple Identifiers to enable.
