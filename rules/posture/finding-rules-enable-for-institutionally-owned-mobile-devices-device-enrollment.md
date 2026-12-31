# Enable for institutionally owned mobile devices- device enrollment
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000016
FType: For institutionally owned mobile devices- device enrollment is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-for-institutionally-owned-mobile-devices-device-enrollment

## Description

Allowing company/school-owned iOS or iPadOS devices to be enrolled using the Account-Driven User Enrollment flow. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'devices' tab go to " Enable for personally owned mobile devices" under account-driven device enrollment. Choose the recommended value for this setting. [Disable]
