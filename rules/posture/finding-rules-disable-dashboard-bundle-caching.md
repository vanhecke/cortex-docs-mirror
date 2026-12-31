# Disable dashboard bundle caching
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000193
FType: Dashboard bundle caching is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-dashboard-bundle-caching

## Description

Caching now updates only the dashboard elements that have changed instead of a full refresh with every user interaction. This can cause data inconsistency issues with the apis. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Analytics, and select Settings. Select Disable dashboard bundle caching
