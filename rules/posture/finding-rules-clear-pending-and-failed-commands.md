# Clear pending and failed commands
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE
FID: 160000023
FType: Clear pending and failed commands is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/clear-pending-and-failed-commands

## Description

Clears computer and mobile device information from the Management History category on the History tab in inventory information during re-enrollment. Recommended Value: Should be equal to [ DELETE_NOTHING ]

## Remediation

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "re-enrollment" tab. Choose the recommended value for the setting "Clear pending and failed commands". [Disable]
