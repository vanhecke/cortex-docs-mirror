# Ensure screensaver is set to start in 20 minutes or less in macOS
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000570
FType: Screensaver is set to start in 20 minutes or less in macOS is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-screensaver-is-set-to-start-in-20-minutes-or-less-in-macos

## Description

Ensure screensaver is set to start in 20 minutes or less in macOS to automatically lock the screen after inactivity, preventing unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
