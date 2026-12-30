# Privileged account can be delegated

ID: posture/detection-rules-privileged-account-can-be-delegated
Severity: High
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004), TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies privileged accounts that are allowed for delegation. When a privileged account is not marked as 'Account is sensitive and cannot be delegated', it can be impersonated through Kerberos delegation by any service configured for delegation. This combination of privilege and delegatability creates a significant risk for privilege escalation and lateral movement attacks.

## Response

Mark the privileged account as 'Account is sensitive and cannot be delegated' in Active Directory. In Active Directory Users and Computers, open the account properties, go to the Account tab, and check the 'Account is sensitive and cannot be delegated' option. This prevents the account from being impersonated through Kerberos delegation. Additionally, consider adding the account to the Protected Users group which automatically prevents delegation.
