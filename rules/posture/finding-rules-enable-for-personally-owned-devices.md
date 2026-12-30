# Enable for personally owned devices

ID: posture/finding-rules-enable-for-personally-owned-devices
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls and checks if users can enroll their own (non-institutional) Macs, iPhones, or iPads into Jamf Pro using a browser-based process. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'devices' tab go to " Enable for personally owned devices". Choose the recommended value for this setting. [Disable]
