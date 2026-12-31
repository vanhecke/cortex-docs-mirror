# Service account with password not required
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-with-password-not-required

## Description

Identifies service accounts where the PasswordNotRequired flag is set. This allows authentication without any credential check, creating a high-risk condition for unauthorized access.

## Remediation

Remove the PasswordNotRequired flag from the service account. Set a strong password on the account and clear the PASSWD_NOTREQD flag using PowerShell: Set-ADUser -Identity -PasswordNotRequired $false. Consider migrating to Group Managed Service Accounts (gMSA).
