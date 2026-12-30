# Non-privileged user with DCSync rights on the domain

ID: posture/detection-rules-non-privileged-user-with-dcsync-rights-on-the-domain
Severity: Critical
Type: Detection
MITRE: T1003 (T1003) (T1003)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-privileged identities with DCSync (DS-Replication-Get-Changes-All) rights on the domain. DCSync enables replication of all password hashes from Active Directory.

## Response

Remove DS-Replication-Get-Changes and DS-Replication-Get-Changes-All permissions from non-privileged identities on the domain object. Only Domain Controllers and authorized replication accounts should have these rights.
