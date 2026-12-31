# Enable for institutionally owned devices
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000012
FType: For institutionally owned devices is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-for-institutionally-owned-devices

## Description

Allow users to enroll devices by going to https://JAMF_PRO_URL.jamfcloud.com/enroll (hosted in Jamf Cloud) or https://JAMF_PRO_URL.com:8443/enroll (hosted on-premise). Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'devices' tab go to " Enable for institutionally owned devices". Choose the recommended value for this setting. [Disable]
