# Guest account in a privileged group

ID: posture/detection-rules-guest-account-in-a-privileged-group
Severity: High
Type: Detection
MITRE: T1078 (T1078) (T1078), T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies the built-in Guest account (RID 501) as a member of a privileged Active Directory group. Guest membership in high-privilege groups is a security risk that allows anonymous or low-privilege users to gain elevated domain access.

## Response

Remove the Guest account from all privileged groups immediately. The built-in Guest account should never be a member of groups such as Domain Admins, Enterprise Admins, or Schema Admins. Investigate how the Guest account was added to these groups, as it may indicate a compromise.
