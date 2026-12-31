# Enable SOAP content type checking for ServiceNow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000424
FType: SOAP content type checking for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-soap-content-type-checking-for-servicenow

## Description

Enforce content type checking for SOAP requests in ServiceNow to ensure data integrity and security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.soap.require_content_type_xml' as true. For setting ServiceNow properties, see Add system property documentation.
