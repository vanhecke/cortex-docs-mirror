# Resolve unsecure account attributes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000309
FType: Resolve unsecure account attributes is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/resolve-unsecure-account-attributes

## Description

Resolve unsecure account attributes, Improves security by addressing account attributes that can be exploited. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of exposed entities that has unsecure account attributes. Take appropriate action on those entities by removing their unsecure settings. To achieve a full score, you must remediate all exposed entities.
