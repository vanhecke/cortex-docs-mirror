# Enable session timeout for web users for Okta

ID: posture/finding-rules-enable-session-timeout-for-web-users-for-okta
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure session timeouts for Okta web users to log them out after inactivity, reducing the risk of unauthorized access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In Okta's dashboard - Go to Security > Authentication panel. Go to "Sign On" If there isn't a policy - select "Add New Okta Sing-on Policy". If a policy exists - select "Add rule In the window, go to "Session management" and set the properties as following - Maximum Okta session lifetime to 30 days or below. Expire session after user has been idle on Okta for 120 minutes or below. Persist session cookies across browser sessions to Disable.
