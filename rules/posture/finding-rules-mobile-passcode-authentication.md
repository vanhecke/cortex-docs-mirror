# Mobile Passcode Authentication

ID: posture/finding-rules-mobile-passcode-authentication
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When enabled, all members who access Slack from a unmanaged mobile device will be required to enter a passcode after a set amount of time away from the app. Recommended Value: Should be one of these values: [ Immediately ], [ After 5 minutes ], [ After 15 minutes ]

## Response

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings'. Navigate to the 'Device setting' section. Navigate to the 'Mobile Passcode' section. Click on the 'Enable' button. Select the suggested value from the 'Require mobile passcode' dropdown. Select the 'Don’t show any message content in notifications' option from notification previews. Click the 'Save' button.
