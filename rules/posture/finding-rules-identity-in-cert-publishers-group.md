# Identity in Cert Publishers group
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000049
FType: Identity in Cert Publishers group
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-in-cert-publishers-group

## Description

Identifies accounts that are members of the Cert Publishers group. Members of this group can publish certificates to Active Directory and introduce potentially harmful Certificate Authorities trusted by all domain clients.
