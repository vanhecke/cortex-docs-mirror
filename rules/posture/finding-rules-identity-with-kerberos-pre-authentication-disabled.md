# Identity with Kerberos pre-authentication disabled
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000004
FType: Identity with Kerberos pre-authentication disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-kerberos-pre-authentication-disabled

## Description

Identifies accounts where Kerberos pre-authentication is disabled. This exposes the account to offline password-guessing attacks (e.g. AS-REP roasting).
