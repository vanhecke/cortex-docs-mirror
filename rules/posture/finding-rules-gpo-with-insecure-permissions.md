# GPO with insecure permissions
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
FID: 90000036
FType: GPO with insecure permissions
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/gpo-with-insecure-permissions

## Description

Identifies Group Policy Objects with dangerous permissions granted to non-privileged identities. Compromised GPO permissions can be used to push malicious settings to all affected computers and users.
