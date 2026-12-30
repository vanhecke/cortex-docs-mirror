# Enable session timeout for web users for Atlassian

ID: posture/finding-rules-enable-session-timeout-for-web-users-for-atlassian
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure session timeouts for web users to automatically log them out after a period of inactivity, reducing the risk of unauthorized access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To select an idle session duration from an authentication policy: Go to admin.atlassian.com. Select your organization if you have more than one. Select Security > Authentication policies. Select Edit for the policy you want to modify. On the Settings page, select length of time for Idle session duration. The value should be equal to or lower than 2 hours.
