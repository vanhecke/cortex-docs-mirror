# Trust with insecure configuration
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_TRUST
Clouds: ON_PREM
FID: 90000041
FType: Trust with insecure configuration
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/trust-with-insecure-configuration

## Description

Captures Active Directory domain trust configuration attributes and computes insecure configuration flags. This finding identifies trusts with dangerous attributes (TGT delegation, PIM trust), legacy NT4 compatible trusts, disabled SID filtering, and inactive trusts. It serves as the data source for detection rules that identify specific trust misconfiguration patterns.
