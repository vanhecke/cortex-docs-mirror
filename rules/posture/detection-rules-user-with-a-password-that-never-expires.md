# User with a password that never expires
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-a-password-that-never-expires

## Description

Identifies user accounts with passwords that never expire. Non-expiring passwords increase the risk of long-term credential compromise.

## Remediation

Remove the PasswordNeverExpires flag from the user account. In Active Directory Users and Computers, open the account properties and uncheck 'Password never expires'. Ensure the domain password policy enforces regular password changes.
