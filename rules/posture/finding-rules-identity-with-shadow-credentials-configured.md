# Identity with shadow credentials configured
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000047
FType: Identity with shadow credentials configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-shadow-credentials-configured

## Description

Identifies accounts with the msDS-KeyCredentialLink attribute set. Shadow credentials can be used to authenticate as the account without knowing its password, bypassing standard authentication controls. Tools like Whisker and pyWhisker can set this attribute.
