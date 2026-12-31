# Identity supports Kerberos DES encryption
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000011
FType: Identity supports Kerberos DES encryption
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-supports-kerberos-des-encryption

## Description

Identifies accounts with weak DES Kerberos encryption enabled. DES is cryptographically weak and enables attackers to crack Kerberos traffic far more easily.
