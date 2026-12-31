# Modify unsecure Kerberos delegations to prevent impersonation
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000302
FType: Modify unsecure Kerberos delegations to prevent impersonation is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/modify-unsecure-kerberos-delegations-to-prevent-impersonation

## Description

Modify unsecure Kerberos delegations to prevent impersonation, Enhances Kerberos security by preventing unauthorized access via delegation. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of exposed entities to discover which of your non-domain controller entities are configured for unsecure Kerberos delegation. Take appropriate action on those at-risk users, such as removing their unconstrained attribute or changing it to a more secure constrained delegation. To achieve a full score, you must remediate all exposed entities.
