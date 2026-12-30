# Token Default Expiration

ID: posture/finding-rules-token-default-expiration
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The setting is used to set the default expiration time for tokens created where expiration is not set individually. Recommended Value: Should not be equal to [ never ]

## Response

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the Settings and select 'Tokens' under the 'Users and Authentication' section. Click on the 'Token Settings' button. Set the 'Token Authentication' toggle button to the suggested option on the 'Token Settings' pop window. Enter the suggested value in the 'Default Expiration' field in a relative time (Example: +10m, +20h, +30d) format. Click on the 'Save' button and close the pop window.
