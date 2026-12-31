# Identity with RBCD Enabled
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000012
FType: Identity with RBCD enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-rbcd-enabled

## Description

Identifies accounts that have Resource-Based Constrained Delegation (RBCD) enabled. RBCD allows specifying which accounts can delegate to the resource, but if misconfigured it can lead to compromise.
