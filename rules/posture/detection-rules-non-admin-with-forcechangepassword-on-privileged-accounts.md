# Non-admin with ForceChangePassword on privileged accounts

ID: posture/detection-rules-non-admin-with-forcechangepassword-on-privileged-accounts
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0006 (TA0006) (TA0006), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-admin identities with ForceChangePassword rights on privileged accounts. This allows resetting the target's password without knowing the current password.

## Response

Remove the ForceChangePassword (User-Force-Change-Password) extended right from non-admin identities on privileged accounts. Review ACEs with extended right GUID 00299570-246d-11d0-a768-00aa006e0529 and GenericAll permissions.
