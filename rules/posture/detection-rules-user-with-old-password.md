# User with old password

ID: posture/detection-rules-user-with-old-password
Severity: Low
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies user accounts with passwords that have not been changed for over 180 days. Old passwords increase the risk of compromise if credentials have been leaked or stolen.

## Response

Reset the user account password and enforce a password expiration policy. Ensure the domain password policy requires regular password changes.
