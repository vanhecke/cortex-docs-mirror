# Service account with a password that never expires
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-with-a-password-that-never-expires

## Description

Identifies service accounts with passwords that never expire. Non-expiring passwords increase the risk of long-term credential compromise.

## Remediation

Remove the PasswordNeverExpires flag from the service account. Implement a password rotation policy for service accounts. Consider migrating to Group Managed Service Accounts (gMSA) which provide automatic password rotation.
