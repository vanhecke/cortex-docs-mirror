# Enable app request in self service for IOS

ID: posture/finding-rules-enable-app-request-in-self-service-for-ios
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow specified users to request APP Store apps directly from self service (IPad apps only) [SMTP and static user groups should be configured]. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Self service option and go to "App Request Form" tab. Choose the recommended value for the setting "Enable App Request in Self Service for IOS". [Disable]
