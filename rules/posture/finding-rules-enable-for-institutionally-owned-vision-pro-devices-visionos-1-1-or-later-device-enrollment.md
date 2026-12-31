# Enable for institutionally owned Vision Pro devices. (visionOS 1.1 or later)- device enrollment
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000017
FType: For institutionally owned Vision Pro devices. (visionOS 1.1 or later)- device enrollment is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-for-institutionally-owned-vision-pro-devices-visionos-1-1-or-later-device-enrollment

## Description

refers to allowing Apple Vision Pro devices that are owned by your organization to be enrolled via Account-Driven Device Enrollment. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'devices' tab go to " Enable for personally owned Vision pro devices" under account-driven device enrollment. Choose the recommended value for this setting. [Disable]
