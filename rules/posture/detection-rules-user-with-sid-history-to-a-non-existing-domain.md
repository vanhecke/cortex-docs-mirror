# User with SID history to a non-existing domain

ID: posture/detection-rules-user-with-sid-history-to-a-non-existing-domain
Severity: High
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies users with SID history entries pointing to non-existing or decommissioned domains. These can be abused for unauthorized access to resources that trust the old domain.

## Response

Review and remove SID history entries that point to non-existing domains. Use PowerShell to clear the sIDHistory attribute: Set-ADUser -Identity -Remove @{sIDHistory=}
