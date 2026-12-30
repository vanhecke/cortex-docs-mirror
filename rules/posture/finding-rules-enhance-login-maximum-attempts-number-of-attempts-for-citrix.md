# Enhance 'login maximum attempts' - Number of attempts for Citrix

ID: posture/finding-rules-enhance-login-maximum-attempts-number-of-attempts-for-citrix
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Limit the number of login attempts allowed before locking the account in Citrix to prevent unauthorized access through repeated attempts. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: In Citrix Share file dashboard- Go to "Settings>Admin Settings". Go to "Security>Login & Security Policy". In "Account lock-out configuration" and set at least five in "failed log in attempts".
