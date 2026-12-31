# Identity with adminCount attribute set
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000019
FType: Identity with adminCount attribute set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-admincount-attribute-set

## Description

Identifies accounts that have the adminCount attribute set to 1. The adminCount attribute is automatically set by the Security Descriptor Propagator (SDProp) process when an account is added to a privileged group. This attribute is not automatically cleared when the account is removed from the privileged group.
