# Semantic model owners can choose to automatically update semantic models from files imported from OneDrive or SharePoint
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003105
FType: Semantic model owners can choose to automatically update semantic models from files imported from OneDrive or SharePoint is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/semantic-model-owners-can-choose-to-automatically-update-semantic-models-from-files-imported

## Description

Semantic model owners can choose to allow semantic models to be automatically updated with changes made to the corresponding Power BI files (.pbix) stored in OneDrive or SharePoint. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Semantic model owners can choose to automatically update semantic models from files imported from OneDrive or SharePoint' under Intergration settings Toggle to the suggested recommended value.
