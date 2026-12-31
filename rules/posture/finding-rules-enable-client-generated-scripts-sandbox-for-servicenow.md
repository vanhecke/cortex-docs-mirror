# Enable client generated scripts sandbox for ServiceNow
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000421
FType: Client generated scripts sandbox for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-client-generated-scripts-sandbox-for-servicenow

## Description

Enable a sandbox environment for client-generated scripts in ServiceNow to isolate and secure script execution. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.script.use.sandbox' as true. For setting ServiceNow properties, see Add system property documentation.
