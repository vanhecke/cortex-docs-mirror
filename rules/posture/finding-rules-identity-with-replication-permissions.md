# Identity with replication permissions
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_GENERIC_PRINCIPAL; AD_GROUP; AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000050
FType: Identity with replication permissions
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-replication-permissions

## Description

Identifies identities with DS-Replication-Get-Changes or DS-Replication-Get-Changes-All permissions on the domain, enabling DCSync attacks.
