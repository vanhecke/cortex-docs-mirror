# Disable recipe source data caching
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000190
FType: Recipe source data caching is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-recipe-source-data-caching

## Description

When you first run a recipe, Data Prep now caches the input data, storing a copy of the source data in cached files. To save time during subsequent recipe runs, Data Prep uses the cached data instead of extracting the same data again. To use input caching, the recipe must extract data from all fields in the source. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Input caching is enabled by default. To disable input caching, from Setup, in the Quick Find box, enter Analytics, click Settings, and then select Disable Recipe Input Dataset Caching. You can disable this option to have more consistent recipe runtimes.
