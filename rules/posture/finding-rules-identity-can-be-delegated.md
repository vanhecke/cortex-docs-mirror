# Identity can be delegated
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000018
FType: Identity can be delegated
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-can-be-delegated

## Description

Identifies accounts that do not have the 'Account is sensitive and cannot be delegated' flag set (NOT_DELEGATED UAC flag). These accounts can be impersonated through Kerberos delegation attacks, enabling lateral movement and privilege escalation.
