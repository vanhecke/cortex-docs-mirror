# Shadow Credentials write access on privileged object

ID: posture/detection-rules-shadow-credentials-write-access-on-privileged-object
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0006 (TA0006) (TA0006), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-privileged identities with write access to msDS-KeyCredentialLink on privileged objects. This can be abused to add shadow credentials and authenticate as the target account.

## Response

Remove write permissions to msDS-KeyCredentialLink from non-privileged identities. Review ACEs that grant WriteProperty to GUID 5b47d60f-6090-40b2-9f37-2a4de88f3063, GenericAll, or GenericWrite. Only Domain Admins should have write access to this attribute on privileged accounts.
