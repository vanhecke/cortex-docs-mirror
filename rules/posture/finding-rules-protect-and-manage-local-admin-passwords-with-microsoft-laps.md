# Protect and manage local admin passwords with Microsoft LAPS
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000306
FType: Protect and manage local admin passwords with Microsoft LAPS is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/protect-and-manage-local-admin-passwords-with-microsoft-laps

## Description

Protect and manage local admin passwords with Microsoft LAPS, Secures local admin passwords by managing them with Microsoft's Local Administrator Password Solution (LAPS). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of domains and devices not configured for Microsoft LAPS. Deploy Microsoft LAPS to actively manage the local administrator password of your devices. This is done through Active Directory along with Group Policy client-side extensions that will be installed on each Windows operating system. To achieve a full score, you must remediate all exposed entities.
