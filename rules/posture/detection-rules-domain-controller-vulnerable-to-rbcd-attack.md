# Domain Controller vulnerable to RBCD attack

ID: posture/detection-rules-domain-controller-vulnerable-to-rbcd-attack
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers where non-privileged identities have write access, which can be abused to configure Resource-Based Constrained Delegation (RBCD) and impersonate any user.

## Response

Remove write permissions from non-privileged identities on the Domain Controller object. Review and remove ACEs that grant WriteProperty, GenericAll, or GenericWrite to non-admin users or groups.
