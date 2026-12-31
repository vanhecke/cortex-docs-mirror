# Identity with privileged SID history
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000008
FType: Identity with privileged SID history
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-privileged-sid-history

## Description

Identifies accounts that have privileged SIDs in their sIDHistory attribute. Attackers may inject privileged SIDs into this attribute to grant an account elevated rights without adding it to privileged groups.
