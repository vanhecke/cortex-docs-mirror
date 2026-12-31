# Enable unload request authorization for ServiceNow
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000411
FType: Unload request authorization for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-unload-request-authorization-for-servicenow

## Description

Implement authorization checks for unload requests in ServiceNow to prevent unauthorized data exports. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.basicauth.required.unl' as true. For setting ServiceNow properties, see Add system property documentation.
