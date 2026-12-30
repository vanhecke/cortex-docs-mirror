# Enforce Secure Referrer Policy

ID: posture/finding-rules-enforce-secure-referrer-policy
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When the glide property 'com.glide.security.referrerpolicy' is set to 'default', this property ensures managing the Referrer-Policy HTTP header with the level of information sent that is appropriate for the specific Now Platform page request. This prevents leaks of unauthorized data that may be accessible from other parts of the full URL such as the path and query string. Recommended Value: Should be equal to [ default ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.security.referrerpolicy'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
