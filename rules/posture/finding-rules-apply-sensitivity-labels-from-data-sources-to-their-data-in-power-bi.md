# Apply sensitivity labels from data sources to their data in Power BI
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003070
FType: Apply sensitivity labels from data sources to their data in Power BI is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/apply-sensitivity-labels-from-data-sources-to-their-data-in-power-bi

## Description

Only sensitivity labels from supported data sources will be applied. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Apply sensitivity labels from data sources to their data in Power BI.' under Information protection Toggle to the suggested recommended value for 'Apply sensitivity labels from data sources to their data in Power BI'
