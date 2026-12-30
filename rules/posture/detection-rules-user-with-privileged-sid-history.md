# User with privileged SID history

ID: posture/detection-rules-user-with-privileged-sid-history
Severity: Medium
Type: Detection
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies user accounts that have privileged SIDs in their sIDHistory attribute. Attackers may inject privileged SIDs into this attribute to grant an account elevated rights without adding it to privileged groups.

## Response

Remove the privileged SIDs from the sIDHistory attribute of the user account. Use PowerShell to clear the sIDHistory: Set-ADUser -Identity -Remove @{sIDHistory=}. Investigate how the privileged SIDs were added, as this may indicate a compromise or unauthorized change.
