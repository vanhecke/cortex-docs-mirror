# Enforce HTML Sanitization
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001914
FType: HTML Sanitization is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-html-sanitization

## Description

This property enforces sanitization behavior of translated_html fields on a global level for field assignments. If "com.glide.security.check_unsanitized_html" is not set to the recommended value of "enforce", then an attacker could be able to execute arbitrary javascript in the victim's browser (XSS attacks). Recommended Value: Should be equal to [ enforce ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.security.check_unsanitized_html'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
