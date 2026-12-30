# Enable for institutionally owned Vision Pro devices. (visionOS 1.1 or later)- device enrollment

ID: posture/finding-rules-enable-for-institutionally-owned-vision-pro-devices-visionos-1-1-or-later-device-enrollment
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

refers to allowing Apple Vision Pro devices that are owned by your organization to be enrolled via Account-Driven Device Enrollment. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Global option and go to "User-Initiated enrollment" tab. Under 'devices' tab go to " Enable for personally owned Vision pro devices" under account-driven device enrollment. Choose the recommended value for this setting. [Disable]
