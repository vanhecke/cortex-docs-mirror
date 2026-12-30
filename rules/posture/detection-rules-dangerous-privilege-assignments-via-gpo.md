# Dangerous privilege assignments via GPO

ID: posture/detection-rules-dangerous-privilege-assignments-via-gpo
Severity: Medium
Type: Detection
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies GPOs that assign dangerous Windows privileges such as SeDebugPrivilege, SeBackupPrivilege, SeTcbPrivilege, and SeImpersonatePrivilege. These privileges enable privilege escalation attacks and should only be assigned to administrators.

## Response

Review the dangerous privilege assignments in the GPO and remove any non-admin users or groups. Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment. Ensure that SeDebugPrivilege, SeBackupPrivilege, SeRestorePrivilege, SeTakeOwnershipPrivilege, SeAssignPrimaryTokenPrivilege, SeTcbPrivilege, SeImpersonatePrivilege, and SeLoadDriverPrivilege are only assigned to Administrators.
