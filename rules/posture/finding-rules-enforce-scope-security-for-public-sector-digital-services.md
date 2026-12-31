# Enforce Scope Security for Public Sector Digital Services
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001908
FType: Scope Security for Public Sector Digital Services is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-scope-security-for-public-sector-digital-services

## Description

When the Glide Property 'glide.enforce_security_scope.sn_gsm' is not set to 'true', access to application data from the Public Sector Digital Services application residing in global tables may be accessible based on the ACLs of those global tables. When this property is set to 'true', access to data residing in global tables is only evaluated based off of the ACLs shipped directly in the Public Sector Digital Services application. An unsafe value of this property may lead to information disclosure from overpermissive access controls. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.enforce_security_scope.sn_gsm'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
