# Resolve unsecure domain configurations
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000310
FType: Resolve unsecure domain configurations is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/resolve-unsecure-domain-configurations

## Description

Resolve unsecure domain configurations, Enhances security by fixing domain configurations that can be exploited. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of exposed domains that have unsecure configurations. Take appropriate action on those domains by remediating their unsecure settings. To achieve a full score, you must remediate all exposed entities.
