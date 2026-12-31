# Enable default deny with new ACL rules for ServiceNow
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000422
FType: Default deny with new ACL rules for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-default-deny-with-new-acl-rules-for-servicenow

## Description

Set the default action to deny for new ACL rules in ServiceNow to enforce strict access control. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.sm.default_mode' as true. For setting ServiceNow properties, see Add system property documentation.
