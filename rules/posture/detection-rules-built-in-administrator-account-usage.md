# Built-in Administrator account usage
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/built-in-administrator-account-usage

## Description

Identifies if the built-in Administrator account (SID-500) has been used recently. The built-in Administrator account should be reserved for emergency use only. Regular use of this account increases the risk of credential exposure, as its password is often shared with the Directory Services Restore Mode (DSRM) password. Daily administrative tasks should be performed using individual named accounts.

## Remediation

Stop using the built-in Administrator account for daily operations. Create individual named administrator accounts for each admin and use those instead. Reserve the built-in Administrator account for emergencies only. Consider renaming the built-in Administrator account and setting a long, complex password stored securely.
