# App Store Country Or Region

ID: posture/finding-rules-app-store-country-or-region
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

country-specific version of the Apple App Store that Jamf uses when locating and deploying apps to devices. Recommended Value: Should be equal to [ IN ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Self service option and go to "App Request Form" tab. Choose the recommended value for the setting "App Store Country Or Region". [depends on the region]
