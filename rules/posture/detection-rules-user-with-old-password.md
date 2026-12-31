# User with old password
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-old-password

## Description

Identifies user accounts with passwords that have not been changed for over 180 days. Old passwords increase the risk of compromise if credentials have been leaked or stolen.

## Remediation

Reset the user account password and enforce a password expiration policy. Ensure the domain password policy requires regular password changes.
