# Guest users can work with shared semantic models in their own tenants
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003089
FType: Guest users can work with shared semantic models in their own tenants is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/guest-users-can-work-with-shared-semantic-models-in-their-own-tenants

## Description

Authorized guest users can discover semantic models shared with them in the OneLake data hub (in Power BI Desktop), and then work with these semantic models in their own Power BI tenants. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Guest users can work with shared semantic models in their own tenants' under Export and sharing settings Toggle to the suggested recommended value.
