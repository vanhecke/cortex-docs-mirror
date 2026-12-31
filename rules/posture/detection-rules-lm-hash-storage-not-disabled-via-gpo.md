# LM hash storage not disabled via GPO
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1003 (T1003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/lm-hash-storage-not-disabled-via-gpo

## Description

Identifies GPOs where LM hash storage is not disabled. LM hashes are trivially crackable and can be broken in seconds, allowing attackers to recover plaintext passwords from the AD database.

## Remediation

Enable the 'Network security: Do not store LAN Manager hash value on next password change' setting in the GPO. Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options and set the policy to Enabled. After enabling, all users should change their passwords to ensure LM hashes are no longer stored.
