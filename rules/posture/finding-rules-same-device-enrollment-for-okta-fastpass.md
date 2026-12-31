# Same-Device Enrollment for Okta FastPass
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000072
FType: Same-Device Enrollment for Okta FastPass is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/same-device-enrollment-for-okta-fastpass

## Description

End-users will be prompted to enroll in the same device if the organization is using Okta FastPass; the enrollment process is more seamless when prompting the user to install and set up Okta Verify with fewer steps. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your org in all future Early Access features. You'll receive an email when your org is auto-enrolled into an EA feature, or if auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and don't immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Same-Device Enrollment for Okta FastPass to enable.
