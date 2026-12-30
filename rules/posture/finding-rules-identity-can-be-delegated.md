# Identity can be delegated

ID: posture/finding-rules-identity-can-be-delegated
Severity: Informational
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies accounts that do not have the 'Account is sensitive and cannot be delegated' flag set (NOT_DELEGATED UAC flag). These accounts can be impersonated through Kerberos delegation attacks, enabling lateral movement and privilege escalation.
