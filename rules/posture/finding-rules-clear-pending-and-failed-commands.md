# Clear pending and failed commands

ID: posture/finding-rules-clear-pending-and-failed-commands
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Clears computer and mobile device information from the Management History category on the History tab in inventory information during re-enrollment. Recommended Value: Should be equal to [ DELETE_NOTHING ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "re-enrollment" tab. Choose the recommended value for the setting "Clear pending and failed commands". [Disable]
