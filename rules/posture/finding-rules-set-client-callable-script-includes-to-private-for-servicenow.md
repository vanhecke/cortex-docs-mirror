# Set client-callable script includes to private for ServiceNow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000419
FType: Client-callable script includes to private for ServiceNow is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-client-callable-script-includes-to-private-for-servicenow

## Description

Configure client-callable script includes as private in ServiceNow to restrict access and enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.script.ccsi.ispublic' as false. For setting ServiceNow properties, see Add system property documentation.
