# Semantic models can export data to OneLake
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003104
FType: Semantic models can export data to OneLake is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/semantic-models-can-export-data-to-onelake

## Description

Semantic models configured for OneLake integration can send import tables to OneLake. Once the data is in OneLake, users can include the exported tables in Fabric items, including lakehouses and warehouses. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Semantic models can export data to OneLake' under Intergration settings Toggle to the suggested recommended value.
