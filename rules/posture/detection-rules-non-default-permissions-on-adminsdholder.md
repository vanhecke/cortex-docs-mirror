# Non-default permissions on AdminSDHolder
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_CONTAINER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0003 (TA0003); TA0004 (TA0004)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/non-default-permissions-on-adminsdholder

## Description

Identifies non-default permissions on the AdminSDHolder object. AdminSDHolder controls the ACL template applied to all privileged accounts. Modifying its permissions can grant persistent backdoor access.

## Remediation

Remove non-default permissions from the AdminSDHolder object. Only SYSTEM, Domain Admins, and Enterprise Admins should have permissions on AdminSDHolder. Use ADSI Edit or PowerShell to review and remove unauthorized ACEs.
