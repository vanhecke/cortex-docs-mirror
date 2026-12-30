# Create login events

ID: posture/finding-rules-create-login-events
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Create events that trigger each time a user logs in. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to https://{company domain}.jamfcloud.com/ as admin user. In the left corner click on the settings option. Choose the Computer management option and go to "Check in " tab. Choose the recommended value for the setting "Create login events". [Enable]
