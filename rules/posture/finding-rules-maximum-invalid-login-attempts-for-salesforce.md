# Maximum invalid login attempts for Salesforce

ID: posture/finding-rules-maximum-invalid-login-attempts-for-salesforce
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Limit the number of invalid login attempts in Salesforce to prevent brute force attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From Setup, enter Password Policies in the Quick Find box, then select Password Policies. Under Maximum invalid login attempts, select Lockout users after X failed login attempts and set the number of attempts to your desired limit.
