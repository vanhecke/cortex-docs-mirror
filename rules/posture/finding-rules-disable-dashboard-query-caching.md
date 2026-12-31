# Disable dashboard query caching
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000194
FType: Dashboard query caching is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-dashboard-query-caching

## Description

When you first run a recipe, Data Prep caches the input data, storing a copy of the source data in cached files, by default. To save time during subsequent recipe runs, Data Prep uses the cached data instead of extracting the same data again. To use input caching, the recipe must extract data from all fields in the source. This can cause data inconsistency with the UI. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From Setup, enter Analytics in the Quick Find box, then select Settings. Select Disable Recipe Input Dataset Caching.
