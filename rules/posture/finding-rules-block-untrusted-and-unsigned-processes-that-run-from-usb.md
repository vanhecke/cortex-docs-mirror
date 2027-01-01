# Block untrusted and unsigned processes that run from USB
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000526
FType: Untrusted and unsigned processes that run from USB is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-untrusted-and-unsigned-processes-that-run-from-usb

## Description

Block untrusted and unsigned processes that run from USB devices to prevent malware infections. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
