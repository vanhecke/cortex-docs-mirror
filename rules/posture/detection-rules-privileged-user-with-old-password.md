# Privileged user with old password
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privileged-user-with-old-password

## Description

Identifies privileged user accounts with passwords that have not been changed for over 180 days. Old passwords raise the likelihood of credential reuse and offline cracking exposure.

## Remediation

Reset the password of the privileged user account immediately. Implement a policy requiring privileged accounts to change their passwords at least every 180 days. Consider using a Privileged Access Management (PAM) solution to enforce automatic credential rotation.
