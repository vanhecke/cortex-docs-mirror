# Reduce lateral movement path risk to sensitive entities
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000304
FType: Reduce lateral movement path risk to sensitive entities is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/reduce-lateral-movement-path-risk-to-sensitive-entities

## Description

Reduce lateral movement path risk to sensitive entities, Limits attackers' ability to move laterally within the network to access sensitive data. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of exposed entities displaying sensitive entities with lateral movement paths risk with recommended actions on how to reduce the number of non-sensitive accounts for each path. To achieve a full score, you must remediate all exposed entities.
