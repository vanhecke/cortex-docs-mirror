# Privileged user with Kerberos pre-auth disabled
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privileged-user-with-kerberos-pre-auth-disabled

## Description

Identifies privileged users with Kerberos pre-authentication disabled. This exposes the account to offline password-guessing attacks (e.g. AS-REP roasting).

## Remediation

Enable Kerberos pre-authentication for this privileged account. In Active Directory Users and Computers, open the account properties, go to the Account tab, and uncheck 'Do not require Kerberos preauthentication'. After enabling pre-auth, reset the account password as it may have already been compromised.
