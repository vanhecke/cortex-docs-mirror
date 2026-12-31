# Identity does not support AES encryption
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000010
FType: Identity does not support AES encryption
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-does-not-support-aes-encryption

## Description

Identifies accounts that are not configured to support AES encryption. These accounts likely fall back to weaker encryption protocols like RC4, which are vulnerable to Kerberoasting attacks.
