# Enable HTML Sanitizer within Virtual Agent

ID: posture/finding-rules-enable-html-sanitizer-within-virtual-agent
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This property controls the whether the HTMLSanitizerService is enabled. If "com.glide.cs.html.sanitizer.enabled" is not set to "true", then a Stored Cross-Site Scripting (XSS) attack is possible in the VA web client. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.cs.html.sanitizer.enabled'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
