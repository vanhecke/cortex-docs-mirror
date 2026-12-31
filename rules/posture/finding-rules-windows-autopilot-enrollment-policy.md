# Windows Autopilot Enrollment Policy
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000063
FType: Windows Autopilot Enrollment Policy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/windows-autopilot-enrollment-policy

## Description

IT administrators will have the capability to create contextual access policies for Windows Autopilot enrollment requests. The feature is only supported on Okta Identity Engine (OIE). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature, or if auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and does not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Windows Autopilot Enrollment Policy" to enable.
