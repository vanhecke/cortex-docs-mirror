# LM hash storage not disabled via GPO

ID: posture/detection-rules-lm-hash-storage-not-disabled-via-gpo
Severity: Low
Type: Detection
MITRE: T1003 (T1003) (T1003)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies GPOs where LM hash storage is not disabled. LM hashes are trivially crackable and can be broken in seconds, allowing attackers to recover plaintext passwords from the AD database.

## Response

Enable the 'Network security: Do not store LAN Manager hash value on next password change' setting in the GPO. Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options and set the policy to Enabled. After enabling, all users should change their passwords to ensure LM hashes are no longer stored.
