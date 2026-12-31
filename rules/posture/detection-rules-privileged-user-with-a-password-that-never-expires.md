# Privileged user with a password that never expires
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privileged-user-with-a-password-that-never-expires

## Description

Identifies privileged accounts with PasswordNeverExpires enabled. This allows long-term use of the same credential, increasing the risk of compromise if the password is ever exposed.

## Remediation

Remove the PasswordNeverExpires flag from the privileged user account. In Active Directory Users and Computers, open the account properties and uncheck 'Password never expires'. Implement a password rotation policy that requires regular password changes for privileged accounts.
