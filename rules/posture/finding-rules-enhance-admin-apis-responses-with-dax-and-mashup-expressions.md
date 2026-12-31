# Enhance admin APIs responses with DAX and mashup expressions
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003157
FType: Enhance admin APIs responses with DAX and mashup expressions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enhance-admin-apis-responses-with-dax-and-mashup-expressions

## Description

Users and service principals eligible to call Power BI admin APIs will get detailed metadata about queries and expressions comprising Power BI items. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the Allow 'Enhance admin APIs responses with DAX and mashup expressions' under Admin API settings Choose the toogle button according to the suggested recommended value .
