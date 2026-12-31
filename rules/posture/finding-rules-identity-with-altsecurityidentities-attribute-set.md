# Identity with altSecurityIdentities attribute set
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000038
FType: Identity with altSecurityIdentities attribute set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-altsecurityidentities-attribute-set

## Description

Identifies accounts with the altSecurityIdentities attribute configured. The altSecurityIdentities attribute is used to create mappings for X.509 certificates and external Kerberos accounts. When configured, it can allow impersonation or unauthorized access if values are added that map to other accounts.
