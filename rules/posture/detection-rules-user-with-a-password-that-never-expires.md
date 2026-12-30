# User with a password that never expires

ID: posture/detection-rules-user-with-a-password-that-never-expires
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies user accounts with passwords that never expire. Non-expiring passwords increase the risk of long-term credential compromise.

## Response

Remove the PasswordNeverExpires flag from the user account. In Active Directory Users and Computers, open the account properties and uncheck 'Password never expires'. Ensure the domain password policy enforces regular password changes.
