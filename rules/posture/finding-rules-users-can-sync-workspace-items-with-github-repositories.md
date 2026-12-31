# Users can sync workspace items with GitHub repositories
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003132
FType: Users can sync workspace items with GitHub repositories is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-sync-workspace-items-with-github-repositories

## Description

Users can select GitHub as their Git provider and sync items in their workspaces with GitHub repositories. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Users can sync workspace items with GitHub repositories' underGit Integration settings Choose the toogle button according to the suggested recommended value .
