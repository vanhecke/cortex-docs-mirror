# Inactive service account

ID: posture/detection-rules-inactive-service-account
Severity: Low
Type: Detection
Tactics: TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts that have not authenticated for over 180 days. Inactive accounts increase the attack surface and can be exploited by attackers to maintain persistence.

## Response

Review the inactive service account and determine if it is still needed. If the account is no longer required, disable it immediately and schedule it for deletion after a monitoring period. If the account is still needed, investigate why it has not authenticated and update its credentials.
