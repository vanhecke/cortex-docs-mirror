# Non-admin with ForceChangePassword on privileged accounts
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_GENERIC_PRINCIPAL; AD_GROUP; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0003 (TA0003)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/non-admin-with-forcechangepassword-on-privileged-accounts

## Description

Identifies non-admin identities with ForceChangePassword rights on privileged accounts. This allows resetting the target's password without knowing the current password.

## Remediation

Remove the ForceChangePassword (User-Force-Change-Password) extended right from non-admin identities on privileged accounts. Review ACEs with extended right GUID 00299570-246d-11d0-a768-00aa006e0529 and GenericAll permissions.
