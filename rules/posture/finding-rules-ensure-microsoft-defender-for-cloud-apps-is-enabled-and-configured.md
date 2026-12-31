# Ensure Microsoft Defender for Cloud Apps is enabled and configured
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000338
FType: Microsoft Defender for Cloud Apps is enabled and configured is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-microsoft-defender-for-cloud-apps-is-enabled-and-configured

## Description

Enable and properly configure Microsoft Defender for Cloud Apps to monitor and protect cloud applications. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Enable Defender for Cloud Apps by the following instructions: https://learn.microsoft.com/en-us/defender-cloud-apps/get-started
