# Enable session timeout for web users for Citrix

ID: posture/finding-rules-enable-session-timeout-for-web-users-for-citrix
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure session timeouts for web users in Citrix to automatically log them out after a period of inactivity, reducing the risk of unauthorized access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Login & Security Policy". In "Authentication" set "log inactive users out after" at least 1 hour.
