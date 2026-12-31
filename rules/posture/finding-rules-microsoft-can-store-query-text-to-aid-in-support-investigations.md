# Microsoft can store query text to aid in support investigations
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003111
FType: Microsoft can store query text to aid in support investigations is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/microsoft-can-store-query-text-to-aid-in-support-investigations

## Description

Query text for some items, including semantic models, is securely stored for usage during support investigations. Turn off this setting to stop the service from storing query text. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Microsoft can store query text to aid in support investigations' under Audit and usage settings Choose the Checkbox according to the suggested recommended value.
