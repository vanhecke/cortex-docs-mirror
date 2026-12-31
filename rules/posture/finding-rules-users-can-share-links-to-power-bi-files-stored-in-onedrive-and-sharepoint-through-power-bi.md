# Users can share links to Power BI files stored in OneDrive and SharePoint through Power BI Desktop (preview)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003102
FType: Users can share links to Power BI files stored in OneDrive and SharePoint through Power BI Desktop (preview) is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-share-links-to-power-bi-files-stored-in-onedrive-and-sharepoint-through-power-bi

## Description

Users who have saved Power BI files (.pbix) to OneDrive and SharePoint can share links to those files using Power BI Desktop. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Users can share links to Power BI files stored in OneDrive and SharePoint through Power BI Desktop' under Intergration settings Toggle to the suggested recommended value.
