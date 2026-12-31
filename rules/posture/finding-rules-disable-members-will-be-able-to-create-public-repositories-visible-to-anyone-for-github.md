# Disable 'Members will be able to create public repositories, visible to anyone' for Github
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000369
FType: Members will be able to create public repositories, visible to anyone' for Github is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-members-will-be-able-to-create-public-repositories-visible-to-anyone-for-github

## Description

Prevent members from creating public repositories in GitHub to maintain control over visibility and access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Public" option in the "Repository creation" section.
