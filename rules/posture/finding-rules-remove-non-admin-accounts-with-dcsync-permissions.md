# Remove non-admin accounts with DCSync permissions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000303
FType: Remove non-admin accounts with DCSync permissions is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remove-non-admin-accounts-with-dcsync-permissions

## Description

Remove non-admin accounts with DCSync permissions, Improves security by removing DCSync permissions from non-admin accounts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Review this list of exposed entities to discover which of your accounts have DCSync permissions and are also non-domain admins. Take appropriate action on those entities by removing their privileged access rights. To achieve the full score, remediate all exposed entities.
