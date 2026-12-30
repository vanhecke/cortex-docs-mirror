# Domain Controller manageable by low-privileged users

ID: posture/detection-rules-domain-controller-manageable-by-low-privileged-users
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers with dangerous permissions granted to non-privileged identities. Only legitimate administrative accounts should be able to manage Domain Controllers.

## Response

Remove the dangerous permissions from non-privileged identities on the Domain Controller object. Use Active Directory Users and Computers or PowerShell to review and remove the risky ACEs. Only Domain Admins and Enterprise Admins should have management access to Domain Controllers.
