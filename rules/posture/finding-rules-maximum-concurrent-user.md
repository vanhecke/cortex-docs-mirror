# Maximum Concurrent User

ID: posture/finding-rules-maximum-concurrent-user
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting determines the number of users that can be active in one account at once. If this number is exceeded, the newest user trying to log in will not be allowed into the account. Recommended Value: Should be equal to [ 1 ]

## Response

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Security' tab. Enter the suggested value in the textbox against 'Maximum Concurrent Sessions Per User'. Click on the 'Save Security Settings' button.
