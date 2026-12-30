# Non-default permissions on AdminSDHolder

ID: posture/detection-rules-non-default-permissions-on-adminsdholder
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0003 (TA0003) (TA0003), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-default permissions on the AdminSDHolder object. AdminSDHolder controls the ACL template applied to all privileged accounts. Modifying its permissions can grant persistent backdoor access.

## Response

Remove non-default permissions from the AdminSDHolder object. Only SYSTEM, Domain Admins, and Enterprise Admins should have permissions on AdminSDHolder. Use ADSI Edit or PowerShell to review and remove unauthorized ACEs.
