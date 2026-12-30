# Computer object with Server Trust Account flag (rogue DC)

ID: posture/detection-rules-computer-object-with-server-trust-account-flag-rogue-dc
Severity: Critical
Type: Detection
MITRE: T1098 (T1098) (T1098)
Tactics: TA0003 (TA0003) (TA0003), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Detects computer objects with the SERVER_TRUST_ACCOUNT (0x2000) UAC flag and Domain Controllers primary group (516) that lack TRUSTED_FOR_DELEGATION, indicating a rogue DC.

## Response

Immediately investigate the computer object. Remove the SERVER_TRUST_ACCOUNT flag from userAccountControl and reset the primary group ID to 515 (Domain Computers). Check for signs of compromise including unauthorized DCSync activity. Review who has DS-Install-Replica permissions on the domain.
