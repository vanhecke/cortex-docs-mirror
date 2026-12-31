# Require Write Access to Access Service Catalog Add Item Page
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001834
FType: Write Access to Access Service Catalog Add Item Page is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-write-access-to-access-service-catalog-add-item-page

## Description

When the Glide Property 'glide.sc.request.add_item_write_access' is not set to 'true', any logged in user can access the Add Catalog Item UI page. This could result in unauthorized operations performed on catalog items. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.sc.request.add_item_write_access'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
