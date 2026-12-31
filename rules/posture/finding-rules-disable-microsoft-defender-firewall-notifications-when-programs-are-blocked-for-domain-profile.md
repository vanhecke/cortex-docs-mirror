# Disable Microsoft Defender Firewall notifications when programs are blocked for Domain profile
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000555
FType: Microsoft Defender Firewall notifications when programs are blocked for Domain profile is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-microsoft-defender-firewall-notifications-when-programs-are-blocked-for-domain-profile

## Description

Disable Microsoft Defender Firewall notifications when programs are blocked for the Domain profile to minimize user interruptions and enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
