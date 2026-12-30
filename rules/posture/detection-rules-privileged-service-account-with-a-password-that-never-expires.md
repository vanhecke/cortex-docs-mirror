# Privileged service account with a password that never expires

ID: posture/detection-rules-privileged-service-account-with-a-password-that-never-expires
Severity: High
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies privileged service accounts with PasswordNeverExpires enabled. This allows long-term use of the same credential, increasing the risk of compromise if the password is ever exposed.

## Response

Remove the PasswordNeverExpires flag from the privileged service account. Implement a password rotation policy for this account. Consider migrating to Group Managed Service Accounts (gMSA) which provide automatic password rotation.
