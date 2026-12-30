# Service account with password not required

ID: posture/detection-rules-service-account-with-password-not-required
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts where the PasswordNotRequired flag is set. This allows authentication without any credential check, creating a high-risk condition for unauthorized access.

## Response

Remove the PasswordNotRequired flag from the service account. Set a strong password on the account and clear the PASSWD_NOTREQD flag using PowerShell: Set-ADUser -Identity -PasswordNotRequired $false. Consider migrating to Group Managed Service Accounts (gMSA).
