# Privileged service account with a password that never expires
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privileged-service-account-with-a-password-that-never-expires

## Description

Identifies privileged service accounts with PasswordNeverExpires enabled. This allows long-term use of the same credential, increasing the risk of compromise if the password is ever exposed.

## Remediation

Remove the PasswordNeverExpires flag from the privileged service account. Implement a password rotation policy for this account. Consider migrating to Group Managed Service Accounts (gMSA) which provide automatic password rotation.
