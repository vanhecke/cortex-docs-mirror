# Disable Microsoft Defender Firewall notifications when programs are blocked for Private profile
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000558
FType: Microsoft Defender Firewall notifications when programs are blocked for Private profile is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-microsoft-defender-firewall-notifications-when-programs-are-blocked-for-private-profile

## Description

Disable Microsoft Defender Firewall notifications when programs are blocked for the Private profile to reduce user interruptions while maintaining protection. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
