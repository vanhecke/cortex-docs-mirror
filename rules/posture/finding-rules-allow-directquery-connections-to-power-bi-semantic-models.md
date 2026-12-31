# Allow DirectQuery connections to Power BI semantic models
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003145
FType: Allow DirectQuery connections to Power BI semantic models is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-directquery-connections-to-power-bi-semantic-models

## Description

DirectQuery connections allow users to make changes to existing semantic models or use them to build new ones. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Allow DirectQuery connections to Power BI semantic models' under Export and sharing settings Toggle to the suggested recommended value.
