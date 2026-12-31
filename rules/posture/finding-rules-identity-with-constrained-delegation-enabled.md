# Identity with constrained delegation enabled
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000029
FType: Identity with constrained delegation enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-constrained-delegation-enabled

## Description

Identifies accounts configured for constrained delegation (msDS-AllowedToDelegateTo). Constrained delegation allows an account to impersonate users to specific services. This finding checks for the protocol transition flag (TRUSTED_TO_AUTH_FOR_DELEGATION), and identifies ghost SPNs (delegation targets whose hosts no longer exist in the environment). This finding serves as the base for detecting specific constrained delegation misconfigurations such as delegation to krbtgt, delegation to DC services, ghost SPN delegation, and protocol transition.
