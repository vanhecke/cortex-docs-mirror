# Ensure that SPF records are published for all Exchange Domains
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000322
FType: SPF records are published for all Exchange Domains is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-spf-records-are-published-for-all-exchange-domains

## Description

Ensure that SPF records are published for all Exchange Domains, Enhances email security and prevents spoofing by publishing SPF records. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: follow the instructions on Set up SPF to help prevent spoofing - Office 365 Microsoft Learn
