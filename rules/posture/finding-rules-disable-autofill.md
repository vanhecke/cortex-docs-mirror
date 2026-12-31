# Disable 'AutoFill'
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000487
FType: AutoFill is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-autofill

## Description

Disable the AutoFill feature to prevent the storage and auto-filling of sensitive information. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Within Microsoft 365 security Go to Vulnerability management > Recommendations Read the relevant security recommendation and choose remediation or exception options.
