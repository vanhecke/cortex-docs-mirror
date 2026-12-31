# Export reports as image files - Workspace admins can enable/disable
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003166
FType: Export reports as image files - Workspace admins can enable/disable is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/export-reports-as-image-files-workspace-admins-can-enable-disable

## Description

Users in the organization can use the export report to file API to export reports as image files. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Export reports as image files' under Export and sharing settings Toggle to the suggested recommended value.
