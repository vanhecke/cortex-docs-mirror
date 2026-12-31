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
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-non-standard-primary-group-id-bc853537-c1b4-4ee2-9a9d-b396f3363e26

## Description

Identifies accounts with non-standard primary group IDs. The primary group ID attribute is not reflected in member/memberOf attributes, and can be used to hide group membership or escalate privileges.
