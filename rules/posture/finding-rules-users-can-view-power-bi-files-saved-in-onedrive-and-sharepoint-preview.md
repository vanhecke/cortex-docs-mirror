# Users can view Power BI files saved in OneDrive and SharePoint (preview)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003101
FType: Users can view Power BI files saved in OneDrive and SharePoint (preview) is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-view-power-bi-files-saved-in-onedrive-and-sharepoint-preview

## Description

Users in the organization can view Power BI files saved in OneDrive for Business or SharePoint document libraries. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Users can view Power BI files saved in OneDrive and SharePoint' under Intergration settings Toggle to the suggested recommended value.
