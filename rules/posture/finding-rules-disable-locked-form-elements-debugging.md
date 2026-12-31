# Disable Locked Form Elements Debugging
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001870
FType: Locked Form Elements Debugging is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-locked-form-elements-debugging

## Description

If "glide.security.explain.write.locks" is not set to the recommended value of "false", then additional debug information is displayed on locked form elements. This could lead to information disclosure. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.security.explain.write.locks'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
