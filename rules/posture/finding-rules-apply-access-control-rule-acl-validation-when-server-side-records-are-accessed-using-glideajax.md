# Apply access control rule (ACL) validation when server-side records are accessed using GlideAjax APIs within a client script for ServiceNow
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000420
FType: Apply access control rule (ACL) validation when server-side records are accessed using GlideAjax APIs within a client script for ServiceNow is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/apply-access-control-rule-acl-validation-when-server-side-records-are-accessed-using-glideajax

## Description

Enforce ACL validation for server-side records accessed via GlideAjax APIs in ServiceNow to ensure proper authorization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.script.secure.ajaxgliderecord' as true. For setting ServiceNow properties, see Add system property documentation.
