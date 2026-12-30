# Inactive computer account

ID: posture/detection-rules-inactive-computer-account
Severity: Low
Type: Detection
Tactics: TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies computer accounts that have not authenticated for over 180 days. Inactive computer accounts increase the attack surface and can be exploited by attackers to maintain persistence.

## Response

Review the inactive computer account. If the machine is decommissioned, remove the account from Active Directory. If the machine should be active, investigate why it has not authenticated and restore connectivity. Regularly audit and clean up stale computer accounts to reduce the attack surface.
