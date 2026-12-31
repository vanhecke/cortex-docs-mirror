# Enable enforcing JSONv2 requests with basic authorization for ServiceNow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000409
FType: Enforcing JSONv2 requests with basic authorization for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-enforcing-jsonv2-requests-with-basic-authorization-for-servicenow

## Description

Enforce basic authorization for JSONv2 requests in ServiceNow to ensure secure API interactions. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.basicauth.required.jsonv2' as true. For setting ServiceNow properties, see Add system property documentation.
