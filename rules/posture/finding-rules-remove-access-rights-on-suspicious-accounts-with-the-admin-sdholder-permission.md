# Remove access rights on suspicious accounts with the Admin SDHolder permission
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000296
FType: Remove access rights on suspicious accounts with the Admin SDHolder permission is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remove-access-rights-on-suspicious-accounts-with-the-admin-sdholder-permission

## Description

Remove access rights on suspicious accounts with the Admin SDHolder permission to prevent potential privilege escalation and unauthorized access to sensitive resources. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review the list of exposed entities to discover which of your non-sensitive accounts have the Admin SDHolder permission. Take appropriate action on those entities by removing their privileged access rights. To achieve the full score, remediate all exposed entities.
