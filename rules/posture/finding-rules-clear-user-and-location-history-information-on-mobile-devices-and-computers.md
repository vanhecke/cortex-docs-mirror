# Clear user and location history information on mobile devices and computers
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000019
FType: Clear user and location history information on mobile devices and computers is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/clear-user-and-location-history-information-on-mobile-devices-and-computers

## Description

Clears computer and mobile device information from the User and Location History category on the History tab in inventory information during re-enrollment. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "re-enrollment" tab. Choose the recommended value for the setting "Clear user and location history information on mobile devices and computers". [Disable]
