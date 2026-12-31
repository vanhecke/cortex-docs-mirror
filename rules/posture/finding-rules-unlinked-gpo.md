# Unlinked GPO
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
FID: 90000033
FType: Unlinked GPO
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/unlinked-gpo

## Description

Identifies Group Policy Objects that are not linked to any site, domain, or organizational unit. Unlinked GPOs have no effect on the environment and create unnecessary clutter that can lead to future misconfigurations if accidentally linked.
