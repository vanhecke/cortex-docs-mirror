# Disable merging of local Microsoft Defender Firewall rules with group policy firewall rules for the Public profile
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000559
FType: Merging of local Microsoft Defender Firewall rules with group policy firewall rules for the Public profile is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-merging-of-local-microsoft-defender-firewall-rules-with-group-policy-firewall-rules-for

## Description

Disable merging of local Microsoft Defender Firewall rules with group policy firewall rules for the Public profile to enforce a consistent security policy. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
