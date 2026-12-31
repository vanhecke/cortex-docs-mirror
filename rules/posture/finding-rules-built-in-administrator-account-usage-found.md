# Built-in Administrator account usage found
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
FID: 90000017
FType: Built-in Administrator account usage found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/built-in-administrator-account-usage-found

## Description

Identifies if the built-in Administrator account (SID-500) has been used recently. The built-in Administrator account should be reserved for emergency use only. Regular use of this account increases the risk of credential exposure, as its password is often shared with the Directory Services Restore Mode (DSRM) password.
