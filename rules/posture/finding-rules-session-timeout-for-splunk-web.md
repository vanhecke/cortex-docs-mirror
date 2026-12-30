# Session Timeout For Splunk Web

ID: posture/finding-rules-session-timeout-for-splunk-web
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting is used to set session timeout for Splunk Web. Recommended Value: Should be equal to [ 30m ]

## Response

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the 'Server Settings' under the 'System' section. Click on the 'General Settings'. Enter the suggested Session timeout value, as relative time modifiers, for example, 3h, 100s, 6d. Navigate to the bottom of the page and click on the 'Save' button.
