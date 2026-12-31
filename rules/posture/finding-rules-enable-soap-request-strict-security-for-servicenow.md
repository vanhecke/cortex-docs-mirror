# Enable SOAP request strict security for ServiceNow
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000425
FType: SOAP request strict security for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-soap-request-strict-security-for-servicenow

## Description

Implement strict security measures for SOAP requests in ServiceNow to protect against vulnerabilities. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.soap.strict_security' as true. For setting ServiceNow properties, see Add system property documentation.
