# Clear software update plans on computers and mobile devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000022
FType: Clear software update plans on computers and mobile devices is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/clear-software-update-plans-on-computers-and-mobile-devices

## Description

Clears all values for software update plans from computer and mobile device inventory information during re-enrollment. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "re-enrollment" tab. Choose the recommended value for the setting "Clear software update plans on computers and mobile devices". [Disable]
