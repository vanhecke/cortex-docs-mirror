# Privileged user with old password

ID: posture/detection-rules-privileged-user-with-old-password
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies privileged user accounts with passwords that have not been changed for over 180 days. Old passwords raise the likelihood of credential reuse and offline cracking exposure.

## Response

Reset the password of the privileged user account immediately. Implement a policy requiring privileged accounts to change their passwords at least every 180 days. Consider using a Privileged Access Management (PAM) solution to enforce automatic credential rotation.
