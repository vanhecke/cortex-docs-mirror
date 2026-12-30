# Inactive privileged account

ID: posture/detection-rules-inactive-privileged-account
Severity: High
Type: Detection
Tactics: TA0003 (TA0003) (TA0003), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies highly privileged accounts that have not authenticated for over 180 days. Dormant privileged accounts increase the attack surface and can be exploited by attackers to maintain persistence.

## Response

Disable the inactive privileged account and remove it from privileged groups. Review whether the account is still needed. If not, schedule it for deletion after a monitoring period. If the account is still required, investigate why it has not been used and update its credentials.
