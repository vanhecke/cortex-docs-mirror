# Lock: Require that all meetings are encrypted using AES
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002478
FType: Require that all meetings are encrypted using AES is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-require-that-all-meetings-are-encrypted-using-aes

## Description

Require that all meetings are encrypted using AES. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "Security", find "Allow use of end-to-end encryption". Toggle this setting.
