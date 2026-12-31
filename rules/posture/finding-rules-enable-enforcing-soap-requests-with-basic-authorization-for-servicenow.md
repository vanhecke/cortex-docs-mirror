# Enable enforcing SOAP requests with basic authorization for ServiceNow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000410
FType: Enforcing SOAP requests with basic authorization for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-enforcing-soap-requests-with-basic-authorization-for-servicenow

## Description

Require basic authorization for SOAP requests in ServiceNow to secure web service communications. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.basicauth.required.soap' as true. For setting ServiceNow properties, see Add system property documentation.
