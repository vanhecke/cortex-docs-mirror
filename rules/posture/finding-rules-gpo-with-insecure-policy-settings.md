# GPO with insecure policy settings
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_GROUP_POLICY_OBJECT
Clouds: ON_PREM
FID: 90000035
FType: GPO with insecure policy settings
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/gpo-with-insecure-policy-settings

## Description

Collects Group Policy Object settings from Active Directory including password policies, Kerberos ticket lifetimes, audit policies, privilege assignments, and LM hash storage configuration. Used as a data source for detection rules that identify insecure GPO configurations.
