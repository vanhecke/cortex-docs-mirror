# Dangerous privilege assignments via GPO
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/dangerous-privilege-assignments-via-gpo

## Description

Identifies GPOs that assign dangerous Windows privileges such as SeDebugPrivilege, SeBackupPrivilege, SeTcbPrivilege, and SeImpersonatePrivilege. These privileges enable privilege escalation attacks and should only be assigned to administrators.

## Remediation

Review the dangerous privilege assignments in the GPO and remove any non-admin users or groups. Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment. Ensure that SeDebugPrivilege, SeBackupPrivilege, SeRestorePrivilege, SeTakeOwnershipPrivilege, SeAssignPrimaryTokenPrivilege, SeTcbPrivilege, SeImpersonatePrivilege, and SeLoadDriverPrivilege are only assigned to Administrators.
