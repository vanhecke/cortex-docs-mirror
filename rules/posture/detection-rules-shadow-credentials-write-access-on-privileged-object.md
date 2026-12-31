# Shadow Credentials write access on privileged object
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006); TA0003 (TA0003)
Tech: T1098 (T1098)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/shadow-credentials-write-access-on-privileged-object

## Description

Identifies non-privileged identities with write access to msDS-KeyCredentialLink on privileged objects. This can be abused to add shadow credentials and authenticate as the target account.

## Remediation

Remove write permissions to msDS-KeyCredentialLink from non-privileged identities. Review ACEs that grant WriteProperty to GUID 5b47d60f-6090-40b2-9f37-2a4de88f3063, GenericAll, or GenericWrite. Only Domain Admins should have write access to this attribute on privileged accounts.
