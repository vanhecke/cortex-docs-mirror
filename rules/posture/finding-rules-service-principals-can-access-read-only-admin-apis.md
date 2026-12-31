# Service principals can access read-only admin APIs
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003115
FType: Service principals can access read-only admin APIs is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/service-principals-can-access-read-only-admin-apis

## Description

Web apps registered in Microsoft Entra ID can use service principals, rather than user credentials, to authenticate to read-only admin APIs. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'service principals to create and use profiles' under Admin API settings Choose the toogle button according to the suggested recommended value .
