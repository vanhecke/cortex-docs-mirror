# Identity with administrative group membership
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000015
FType: Identity with administrative group membership
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-administrative-group-membership

## Description

Identifies identities that belong to highly privileged administrative groups (e.g. Domain Admins, Enterprise Admins). Compromise of these accounts grants full control over the directory.
