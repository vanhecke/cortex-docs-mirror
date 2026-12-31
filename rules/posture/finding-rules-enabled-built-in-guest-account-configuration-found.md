# Enabled built-in guest account configuration found
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_USER
Clouds: ON_PREM
FID: 90000016
FType: Enabled built-in guest account configuration found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enabled-built-in-guest-account-configuration-found

## Description

Identifies if the built-in Guest account is enabled in the Active Directory. The Guest account allows anyone to connect to the domain without a specific identity, which is a significant security risk.
