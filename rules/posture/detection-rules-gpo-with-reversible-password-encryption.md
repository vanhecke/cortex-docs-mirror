# GPO with reversible password encryption
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1003 (T1003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gpo-with-reversible-password-encryption

## Description

Identifies GPOs that enable the 'Store passwords using reversible encryption' policy. When enabled, passwords are stored in a format that can be recovered to plaintext, making them trivially retrievable via a DCSync attack or direct access to the AD database.

## Remediation

Disable the 'Store passwords using reversible encryption' setting in the GPO. Open the Group Policy Management Console, navigate to the GPO, and set Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy > 'Store passwords using reversible encryption' to Disabled. After disabling, all users affected by this policy should change their passwords.
