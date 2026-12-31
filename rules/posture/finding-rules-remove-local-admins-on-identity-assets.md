# Remove local admins on identity assets
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000299
FType: Remove local admins on identity assets is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remove-local-admins-on-identity-assets

## Description

Remove local administrator privileges from identity assets, such as servers or workstations, to reduce the risk of lateral movement or privilege escalation in case of a compromise. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this list of exposed entities to discover which of your accounts have local admin rights on your identity assets. Take appropriate action on those entities by removing their privileged access rights. To achieve the full score, remediate all exposed entities.
