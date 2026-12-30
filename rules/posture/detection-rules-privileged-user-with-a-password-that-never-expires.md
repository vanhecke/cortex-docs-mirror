# Privileged user with a password that never expires

ID: posture/detection-rules-privileged-user-with-a-password-that-never-expires
Severity: High
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies privileged accounts with PasswordNeverExpires enabled. This allows long-term use of the same credential, increasing the risk of compromise if the password is ever exposed.

## Response

Remove the PasswordNeverExpires flag from the privileged user account. In Active Directory Users and Computers, open the account properties and uncheck 'Password never expires'. Implement a password rotation policy that requires regular password changes for privileged accounts.
