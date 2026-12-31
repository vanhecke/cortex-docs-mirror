# User with unconstrained delegation
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-unconstrained-delegation

## Description

Identifies user accounts configured for unconstrained Kerberos delegation. Accounts with unconstrained delegation can be more easily targeted for Kerberos-based attacks as they can impersonate any account.

## Remediation

Reconfigure the account to use constrained delegation or resource-based constrained delegation instead of unconstrained delegation. In Active Directory Users and Computers, open the account properties, go to the Delegation tab, and select 'Trust this user for delegation to specified services only'.
