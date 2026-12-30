# Non-admin with dangerous ACL on privileged objects

ID: posture/detection-rules-non-admin-with-dangerous-acl-on-privileged-objects
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-admin identities with dangerous ACLs (GenericAll, WriteDacl, WriteOwner, GenericWrite) on privileged Active Directory objects.

## Response

Remove the dangerous permissions from the non-admin identity. Review and remove ACEs that grant GenericAll, WriteDacl, WriteOwner, or GenericWrite to non-admin users or groups.
