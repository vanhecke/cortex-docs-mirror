# Remove dormant accounts from sensitive groups
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000300
FType: Remove dormant accounts from sensitive groups is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remove-dormant-accounts-from-sensitive-groups

## Description

Remove dormant or inactive accounts from sensitive groups to minimize the risk of unauthorized access or misuse of privileged permissions associated with those groups. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this security control list of exposed entities to discover which of your sensitive accounts are dormant. Take appropriate action on those entities by removing their privileged access rights or by deleting the account. To achieve a full score, you must remediate all exposed entities.
