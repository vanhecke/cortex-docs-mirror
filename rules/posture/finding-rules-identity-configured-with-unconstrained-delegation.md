# Identity configured with unconstrained delegation
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000007
FType: Identity configured with unconstrained delegation
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-configured-with-unconstrained-delegation

## Description

Identifies accounts configured for unconstrained delegation. This setting allows the account to impersonate any user, enabling attackers to move laterally with elevated privileges if the account is compromised.
