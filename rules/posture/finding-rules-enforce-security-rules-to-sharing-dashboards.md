# Enforce Security Rules to Sharing Dashboards
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001905
FType: Security Rules to Sharing Dashboards is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-security-rules-to-sharing-dashboards

## Description

Apply security rules to the list of users, user groups, and roles that are visible when sharing dashboards. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.cms.dashboards.sharing_with_secure_search'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
