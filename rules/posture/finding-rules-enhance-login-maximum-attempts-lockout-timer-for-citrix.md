# Enhance 'login maximum attempts' - Lockout timer for Citrix

ID: posture/finding-rules-enhance-login-maximum-attempts-lockout-timer-for-citrix
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set a lockout timer after a specified number of failed login attempts in Citrix to prevent brute force attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Login & Security Policy". In "Account lock-out configuration" and set at least three hundred in "failed log in attempts".
