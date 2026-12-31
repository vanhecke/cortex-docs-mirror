# Users can synchronize workspace items with their Git repositories
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003130
FType: Users can synchronize workspace items with their Git repositories is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-synchronize-workspace-items-with-their-git-repositories

## Description

Users can import and export workspace items to Git repositories for collaboration and version control. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Users can synchronize workspace items with their Git repositories' underGit Integration settings Choose the toogle button according to the suggested recommended value .
