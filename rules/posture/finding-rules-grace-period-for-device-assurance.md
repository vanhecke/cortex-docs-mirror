# Grace period for device assurance
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000067
FType: Grace period for device assurance is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/grace-period-for-device-assurance

## Description

Configure the device assurance remediation window, so that users can fix failing conditions to prevent lockout. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization (org) in all future Early Access features. You'll receive an email when your org is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; do not immediately prompt you to view or accept these limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Grace Period" for device assurance to enable.
