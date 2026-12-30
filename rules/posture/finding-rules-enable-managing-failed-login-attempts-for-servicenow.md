# Enable managing failed login attempts for ServiceNow

ID: posture/finding-rules-enable-managing-failed-login-attempts-for-servicenow
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Implement management of failed login attempts in ServiceNow to prevent brute force attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Navigate to System Policy > Script Actions. Search for the name *SNC User. To enable management of failed login attempts, change the Active state of either the SNC User Lockout Check with Auto Unlock or SNC User Lockout Check scripts actions from false to true. To reset the failed login counter after a successful login, you can activate the SNC User Clear script action.
