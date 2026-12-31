# User with password not required
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-password-not-required

## Description

Identifies user accounts where the PasswordNotRequired flag is set. This allows account authentication without a password, significantly increasing unauthorized access risk.

## Remediation

Remove the PasswordNotRequired flag from the user account. Set a strong password on the account and clear the PASSWD_NOTREQD flag using PowerShell: Set-ADUser -Identity -PasswordNotRequired $false.
