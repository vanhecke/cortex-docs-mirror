# Enhance admin APIs responses with detailed metadata
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003156
FType: Enhance admin APIs responses with detailed metadata is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enhance-admin-apis-responses-with-detailed-metadata

## Description

Users and service principals allowed to call Power BI admin APIs may get detailed metadata about Power BI items. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the Allow 'Enhance admin APIs responses with detailed metadata' under Admin API settings Choose the toogle button according to the suggested recommended value .
