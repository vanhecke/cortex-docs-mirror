# KRBTGT account has RBCD write access for non-privileged users
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0006 (TA0006)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/krbtgt-account-has-rbcd-write-access-for-non-privileged-users

## Description

Identifies non-privileged identities with write access on the KRBTGT account, which can be abused to configure Resource-Based Constrained Delegation (RBCD) and impersonate any user.

## Remediation

Remove write permissions from non-privileged identities on the KRBTGT account. Review ACEs that grant WriteProperty, GenericAll, or GenericWrite to non-admin users or groups. Only Domain Admins should have write access to KRBTGT.
