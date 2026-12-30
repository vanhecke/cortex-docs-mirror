# Enforce HTML Sanitization

ID: posture/finding-rules-enforce-html-sanitization
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This property enforces sanitization behavior of translated_html fields on a global level for field assignments. If "com.glide.security.check_unsanitized_html" is not set to the recommended value of "enforce", then an attacker could be able to execute arbitrary javascript in the victim's browser (XSS attacks). Recommended Value: Should be equal to [ enforce ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.security.check_unsanitized_html'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
