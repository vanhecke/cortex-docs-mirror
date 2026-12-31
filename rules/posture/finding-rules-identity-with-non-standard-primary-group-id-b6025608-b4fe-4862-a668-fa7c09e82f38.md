# Identity with non-standard primary group ID
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000013
FType: Identity with non-standard primary group ID
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-non-standard-primary-group-id-b6025608-b4fe-4862-a668-fa7c09e82f38

## Description

Identifies user and computer accounts with non-standard Primary Group IDs (PGIDs). The primarygroupid attribute stores group membership that is not reflected in the member/memberOf attributes. Non-default PGIDs can hide group membership and may be used by attackers to escalate privileges or evade auditing.
