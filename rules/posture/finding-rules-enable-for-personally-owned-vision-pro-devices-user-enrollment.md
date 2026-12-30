# Enable for personally owned Vision Pro devices- user enrollment

ID: posture/finding-rules-enable-for-personally-owned-vision-pro-devices-user-enrollment
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Personal data on devices enrolled via account-driven User Enrollment is retained when the MDM profile is removed. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'devices' tab go to " Enable for personally owned Vision pro devices". Choose the recommended value for this setting. [Disable]
