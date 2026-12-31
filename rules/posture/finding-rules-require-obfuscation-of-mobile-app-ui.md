# Require Obfuscation of Mobile App UI
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001835
FType: Obfuscation of Mobile App UI is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-obfuscation-of-mobile-app-ui

## Description

Blur native mobile application UI when the app enters the background. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.sg.blur_ui_when_backgrounded'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
