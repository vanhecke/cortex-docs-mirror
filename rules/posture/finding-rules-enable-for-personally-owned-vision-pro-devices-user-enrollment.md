# Enable for personally owned Vision Pro devices- user enrollment
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000015
FType: For personally owned Vision Pro devices- user enrollment is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-for-personally-owned-vision-pro-devices-user-enrollment

## Description

Personal data on devices enrolled via account-driven User Enrollment is retained when the MDM profile is removed. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'devices' tab go to " Enable for personally owned Vision pro devices". Choose the recommended value for this setting. [Disable]
