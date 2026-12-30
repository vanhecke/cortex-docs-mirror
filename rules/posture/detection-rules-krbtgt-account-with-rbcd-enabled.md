# krbtgt account with RBCD enabled

ID: posture/detection-rules-krbtgt-account-with-rbcd-enabled
Severity: High
Type: Detection
Tactics: TA0006 (TA0006) (TA0006), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies KRBTGT accounts configured for Resource-Based Constrained Delegation (RBCD). Compromised KRBTGT accounts with RBCD can be used to forge tickets and impersonate any user.

## Response

Remove the RBCD configuration from the KRBTGT account immediately. Clear the msDS-AllowedToActOnBehalfOfOtherIdentity attribute on the KRBTGT account. Investigate how this configuration was set, as it may indicate a compromise.
