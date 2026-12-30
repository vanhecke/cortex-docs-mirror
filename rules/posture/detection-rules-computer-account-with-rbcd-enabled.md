# Computer account with RBCD enabled

ID: posture/detection-rules-computer-account-with-rbcd-enabled
Severity: Medium
Type: Detection
MITRE: T1558 (T1558) (T1558)
Tactics: TA0004 (TA0004) (TA0004), TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies computer accounts configured for Resource-Based Constrained Delegation (RBCD). Compromised accounts with RBCD can be used to impersonate any user to access services on the configured computer.

## Response

Review the RBCD configuration on this computer account. If delegation is not required, clear the msDS-AllowedToActOnBehalfOfOtherIdentity attribute. If delegation is necessary, verify that only authorized principals are listed and that the configuration follows the principle of least privilege.
