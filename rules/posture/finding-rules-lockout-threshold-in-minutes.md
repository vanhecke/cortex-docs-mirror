# Lockout Threshold In Minutes

ID: posture/finding-rules-lockout-threshold-in-minutes
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The setting is used to set the Lockout threshold in minutes, to specify the number of minutes between the time of the first failed login until the failed login attempt counter resets. Recommended Value: At least [ 30 ]

## Response

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Lockout' section, enter the suggested value for the 'Lockout Threshold In Minutes'. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
