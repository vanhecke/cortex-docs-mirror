# Non-privileged users can set Server Trust Account

ID: posture/detection-rules-non-privileged-users-can-set-server-trust-account
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-privileged identities with write permissions on the domain NC head, enabling them to set the Server Trust Account flag and create rogue domain controllers.

## Response

Remove write permissions from non-privileged identities on the domain NC head. Only Domain Admins and Enterprise Admins should have write access to the domain root object. Review ACEs on the domain DN using ADSI Edit or PowerShell.
