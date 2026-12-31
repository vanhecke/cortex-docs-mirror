# Domain Controller manageable by low-privileged users
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-manageable-by-low-privileged-users

## Description

Identifies Domain Controllers with dangerous permissions granted to non-privileged identities. Only legitimate administrative accounts should be able to manage Domain Controllers.

## Remediation

Remove the dangerous permissions from non-privileged identities on the Domain Controller object. Use Active Directory Users and Computers or PowerShell to review and remove the risky ACEs. Only Domain Admins and Enterprise Admins should have management access to Domain Controllers.
