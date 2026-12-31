# Block credential stealing from the Windows local security authority subsystem (lsass.exe)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000524
FType: Credential stealing from the Windows local security authority subsystem (lsass.exe) is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-credential-stealing-from-the-windows-local-security-authority-subsystem-lsass-exe

## Description

Block credential stealing from the Windows Local Security Authority Subsystem (lsass.exe) to protect sensitive information. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
