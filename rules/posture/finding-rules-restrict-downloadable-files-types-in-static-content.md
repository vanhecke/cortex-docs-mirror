# Restrict Downloadable Files Types in Static Content
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001831
FType: Downloadable Files Types in Static Content is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-downloadable-files-types-in-static-content

## Description

This property controls the ability to restrict the types of files that can be downloaded. If "glide.ui.strict_customer_uploaded_static_content" is not set to the recommended value of "true", then it is possible to download any file extension that have been uploaded using the Upload File functionality from static content. This could lead to information disclosure. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.ui.strict_customer_uploaded_static_content'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
