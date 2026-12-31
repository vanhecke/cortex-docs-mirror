# Host with insecure service configuration
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT; SERVER
Clouds: ON_PREM
FID: 90000026
FType: Host with insecure service configuration
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/host-with-insecure-service-configuration-d1a3c631-f9eb-4a6c-94cc-13a290aeb351

## Description

Identifies hosts (such as Domain Controllers) that have an insecure service configuration, such as running the Print Spooler service, lacking enforcement of LDAP, LDAPS, or SMB signing requirements, or having an unexpected UserAccountControl value.
