# Enable user-initiated enrollment for computers

ID: posture/finding-rules-enable-user-initiated-enrollment-for-computers
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow users to enroll computers by going to https://JAMF_PRO_URL.jamfcloud.com/enroll (hosted in Jamf Cloud) or https://JAMF_PRO_URL.com:8443/enroll (hosted on-premise). Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'Computers' tab go to "Enable user-initiated enrollment for computers". Choose the recommended value for this setting. [Disable]
