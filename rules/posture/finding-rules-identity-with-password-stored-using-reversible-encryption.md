# Identity with password stored using reversible encryption
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000022
FType: Identity with password stored using reversible encryption
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-password-stored-using-reversible-encryption

## Description

Identifies accounts configured to store passwords using reversible encryption. This setting effectively stores the password in plain text and exposes it to DCSync and offline attacks.
