# Identity with SIDHistory pointing to a non-existing domain
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000048
FType: Identity with SIDHistory pointing to a non-existing domain
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-with-sidhistory-pointing-to-a-non-existing-domain

## Description

Identifies accounts with SID history entries from a domain different from the account's own domain. These may point to decommissioned or non-existing domains.
