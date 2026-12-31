# Disable 'Allow repository administrators to invite outside collaborators to repositories for this organization for Github
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000367
FType: Allow repository administrators to invite outside collaborators to repositories for this organization for Github is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-allow-repository-administrators-to-invite-outside-collaborators-to-repositories-for

## Description

Prevent repository administrators from inviting external collaborators to GitHub repositories to maintain internal control. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In top right corner of GitHub, click your profile photo, then click Your organizations > Next to the organization, click Settings. Go to Access > Member privileges. Disable "Allow repository administrators to delete issues for this organization" option in the "Admin repository permissions" section.
