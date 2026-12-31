# Per-user data in usage metrics for content creators
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: POWER_BI_TENANT
FID: 160003151
FType: Per-user data in usage metrics for content creators is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/per-user-data-in-usage-metrics-for-content-creators

## Description

Usage metrics for content creators will expose display names and email addresses of users who are accessing content. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Per-user data in usage metrics for content creators' under Audit and usage settings Choose the Checkbox according to the suggested recommended value.
