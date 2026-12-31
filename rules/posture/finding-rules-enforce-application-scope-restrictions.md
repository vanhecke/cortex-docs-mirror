# Enforce Application Scope Restrictions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001920
FType: Application Scope Restrictions is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-application-scope-restrictions

## Description

If the property glide.record.legacy_cross_scope_access_policy_in_script is set to "true", scoped apps can call APIs which should only be available to global apps. This property bypasses the intended access controls on creating and updating records in the global scope. If the property is insecurely set, scoped apps and delegated developers for those scoped apps can create and update records in global tables such as Incident. Recommended Value: Should be equal to [ FALSE ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'alias_filtering_behavior'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
