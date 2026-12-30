# 180 days before the MDM profile expires [ Computers]

ID: posture/finding-rules-180-days-before-the-mdm-profile-expires-computers
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Refers to the lead time that Jamf Pro uses to trigger a reinstallation or renewal of the MDM profile before it expires on managed macOS devices. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "MDM Profile settings" tab. Under 'MDM Profile Renewal for computers' go to "180 days before the MDM profile expires". Choose the recommended value for this setting. [Enable]
