# Disable 'members with admin permissions for repositories can delete or transfer repositories' for Github
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000370
FType: Members with admin permissions for repositories can delete or transfer repositories' for Github is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-members-with-admin-permissions-for-repositories-can-delete-or-transfer-repositories

## Description

Restrict members with admin permissions from deleting or transferring repositories in GitHub to prevent accidental or unauthorized changes. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow members to delete or transfer repositories for this organization" option in the "Admin repository permissions" section.
