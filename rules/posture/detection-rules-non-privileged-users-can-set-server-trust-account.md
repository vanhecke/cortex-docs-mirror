# Non-privileged users can set Server Trust Account
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0003 (TA0003)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/non-privileged-users-can-set-server-trust-account

## Description

Identifies non-privileged identities with write permissions on the domain NC head, enabling them to set the Server Trust Account flag and create rogue domain controllers.

## Remediation

Remove write permissions from non-privileged identities on the domain NC head. Only Domain Admins and Enterprise Admins should have write access to the domain root object. Review ACEs on the domain DN using ADSI Edit or PowerShell.
