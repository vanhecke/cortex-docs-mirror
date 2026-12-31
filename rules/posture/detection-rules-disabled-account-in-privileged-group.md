# Disabled account in privileged group
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0004 (TA0004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/disabled-account-in-privileged-group

## Description

Identifies disabled accounts that remain members of privileged groups. When an account is disabled, it should be removed from privileged groups to prevent accidental reactivation and simplify user management.

## Remediation

Remove the disabled account from all privileged groups. In Active Directory Users and Computers, open the account properties, go to the 'Member Of' tab, and remove the account from privileged groups such as Domain Admins, Enterprise Admins, etc. If the account is no longer needed, schedule it for deletion after a monitoring period.
