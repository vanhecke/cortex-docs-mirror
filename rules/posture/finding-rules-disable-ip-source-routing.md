# Disable IP source routing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000613
FType: Disable IP source routing alerting is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-ip-source-routing

## Description

Disable IP source routing to protect network devices from malicious routing information. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0257]
