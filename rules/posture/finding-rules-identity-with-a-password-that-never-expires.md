# Identity with a password that never expires
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000002
FType: Identity with a password that never expires
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-a-password-that-never-expires

## Description

Identifies accounts where the PasswordNeverExpires flag is set. This increases the risk of long-term credential compromise if the password is exposed or reused.
