# Allow XMLA endpoints and Analyze in Excel with on-premises semantic models
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003093
FType: Allow XMLA endpoints and Analyze in Excel with on-premises semantic models is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-xmla-endpoints-and-analyze-in-excel-with-on-premises-semantic-models

## Description

Users in the organization can use Excel to view and interact with on-premises Power BI semantic models. This also allows connections to XMLA endpoints. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Allow XMLA endpoints and Analyze in Excel with on-premises semantic models' under Intergration settings Toggle to the suggested recommended value.
