# Domain Controller vulnerable to RBCD attack
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0008 (TA0008)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-vulnerable-to-rbcd-attack

## Description

Identifies Domain Controllers where non-privileged identities have write access, which can be abused to configure Resource-Based Constrained Delegation (RBCD) and impersonate any user.

## Remediation

Remove write permissions from non-privileged identities on the Domain Controller object. Review and remove ACEs that grant WriteProperty, GenericAll, or GenericWrite to non-admin users or groups.
