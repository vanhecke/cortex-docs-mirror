# Disable 'Allow running plugins that are outdated'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000485
FType: Allow running plugins that are outdated is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-allow-running-plugins-that-are-outdated

## Description

Disable the option to run outdated plugins to prevent security vulnerabilities. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
