# Identity in Protected Users group
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000021
FType: Identity in Protected Users group
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-in-protected-users-group

## Description

Identifies accounts that are members of the Protected Users group. The Protected Users group provides additional protections against credential theft, including preventing NTLM authentication, Kerberos delegation, and caching of credentials.
