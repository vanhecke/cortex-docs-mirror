# User with password not required

ID: posture/detection-rules-user-with-password-not-required
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies user accounts where the PasswordNotRequired flag is set. This allows account authentication without a password, significantly increasing unauthorized access risk.

## Response

Remove the PasswordNotRequired flag from the user account. Set a strong password on the account and clear the PASSWD_NOTREQD flag using PowerShell: Set-ADUser -Identity -PasswordNotRequired $false.
