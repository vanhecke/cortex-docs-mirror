# Users can export items to Git repositories in other geographical locations
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003131
FType: Users can export items to Git repositories in other geographical locations is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-export-items-to-git-repositories-in-other-geographical-locations

## Description

Turn on this setting to allow users to export items with applied sensitivity labels to their Git repositories. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Users can export items to Git repositories in other geographical locations' underGit Integration settings Choose the toogle button according to the suggested recommended value .
