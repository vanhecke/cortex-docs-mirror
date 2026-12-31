# Semantic Model Execute Queries REST API
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003094
FType: Semantic Model Execute Queries REST API is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/semantic-model-execute-queries-rest-api

## Description

Users in the organization can query semantic models by using Data Analysis Expressions (DAX) through Power BI REST APIs. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Semantic Model Execute Queries REST API' under Intergration settings Toggle to the suggested recommended value.
