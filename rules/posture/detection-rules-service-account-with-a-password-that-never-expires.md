# Service account with a password that never expires

ID: posture/detection-rules-service-account-with-a-password-that-never-expires
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts with passwords that never expire. Non-expiring passwords increase the risk of long-term credential compromise.

## Response

Remove the PasswordNeverExpires flag from the service account. Implement a password rotation policy for service accounts. Consider migrating to Group Managed Service Accounts (gMSA) which provide automatic password rotation.
