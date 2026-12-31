# Remove unsecure SID history attributes from entities
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000308
FType: Remove unsecure SID history attributes from entities is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remove-unsecure-sid-history-attributes-from-entities

## Description

Remove unsecure SID history attributes from entities, Enhances security by removing SID history attributes that can be exploited for unauthorized access Resolve unsecure account attributes, Improves security by addressing account attributes that can be exploited. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of exposed entities that has unsecure SID history attributes. Take appropriate action on those entities by removing their unsecure settings. To achieve a full score, you must remediate all exposed entities.
