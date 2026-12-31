# Disable 'Installation and configuration of Network Bridge on your DNS domain network'
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000582
FType: Installation and configuration of Network Bridge on your DNS domain network is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-installation-and-configuration-of-network-bridge-on-your-dns-domain-network

## Description

Disable 'Installation and configuration of Network Bridge on your DNS domain network' to prevent unauthorized bridging of networks that could lead to security vulnerabilities. Recommended Value: Should be equal to [ true ]

## Remediation

[shared B0261]
