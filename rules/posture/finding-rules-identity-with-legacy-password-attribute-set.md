# Identity with legacy password attribute set
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000030
FType: Identity with legacy password attribute set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-legacy-password-attribute-set

## Description

Detects accounts that have the userPassword LDAP attribute set. The userPassword attribute stores passwords in clear text and can be queried using LDAP, which can potentially expose passwords.
