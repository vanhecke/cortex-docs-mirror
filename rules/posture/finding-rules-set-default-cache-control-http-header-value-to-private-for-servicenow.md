# Set default cache-control HTTP header value to private for ServiceNow
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000416
FType: Default cache-control HTTP header value to private for ServiceNow is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-default-cache-control-http-header-value-to-private-for-servicenow

## Description

Configure the default cache-control HTTP header to private in ServiceNow to prevent caching of sensitive information. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.http.cache_control' as private. For setting ServiceNow properties, see Add system property documentation.
