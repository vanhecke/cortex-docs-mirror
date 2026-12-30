# KRBTGT account has RBCD write access for non-privileged users

ID: posture/detection-rules-krbtgt-account-has-rbcd-write-access-for-non-privileged-users
Severity: Critical
Type: Detection
MITRE: T1558 (T1558) (T1558)
Tactics: TA0004 (TA0004) (TA0004), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies non-privileged identities with write access on the KRBTGT account, which can be abused to configure Resource-Based Constrained Delegation (RBCD) and impersonate any user.

## Response

Remove write permissions from non-privileged identities on the KRBTGT account. Review ACEs that grant WriteProperty, GenericAll, or GenericWrite to non-admin users or groups. Only Domain Admins should have write access to KRBTGT.
