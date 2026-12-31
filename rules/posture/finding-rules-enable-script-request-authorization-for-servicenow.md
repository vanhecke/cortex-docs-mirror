# Enable script request authorization for ServiceNow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000412
FType: Script request authorization for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-script-request-authorization-for-servicenow

## Description

Enforce authorization for script requests in ServiceNow to ensure only authorized scripts are executed. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.basicauth.required.scriptedprocessor' as true. For setting ServiceNow properties, see Add system property documentation.
