# 180 days before the MDM profile expires [ Devices]

ID: posture/finding-rules-180-days-before-the-mdm-profile-expires-devices
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting tells Jamf Pro to begin attempting to renew the MDM profile on managed mobile devices starting 181 days before it expires. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "MDM Profile settings" tab. Under 'MDM Profile Renewal for devices' go to "180 days before the MDM profile expires". Choose the recommended value for this setting. [Enable]
