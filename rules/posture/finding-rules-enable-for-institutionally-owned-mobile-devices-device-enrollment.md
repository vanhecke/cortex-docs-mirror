# Enable for institutionally owned mobile devices- device enrollment

ID: posture/finding-rules-enable-for-institutionally-owned-mobile-devices-device-enrollment
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allowing company/school-owned iOS or iPadOS devices to be enrolled using the Account-Driven User Enrollment flow. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'devices' tab go to " Enable for personally owned mobile devices" under account-driven device enrollment. Choose the recommended value for this setting. [Disable]
