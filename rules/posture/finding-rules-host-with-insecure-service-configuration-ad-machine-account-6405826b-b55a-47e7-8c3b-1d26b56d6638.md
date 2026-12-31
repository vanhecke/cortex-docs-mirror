# Host with insecure service configuration
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
FID: 90000026
FType: Host with insecure service configuration
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/host-with-insecure-service-configuration-ad-machine-account-6405826b-b55a-47e7-8c3b-1d26b56d6638

## Description

Identifies computers that do not have the Local Administrator Password Solution (LAPS) configured. Without LAPS, local administrator passwords may be static or reused across machines.
