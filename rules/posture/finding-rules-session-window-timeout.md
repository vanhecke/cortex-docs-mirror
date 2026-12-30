# Session Window Timeout

ID: posture/finding-rules-session-window-timeout
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sets the expiration time period for the Remember Me cookie. The default value is 15 days and the maximum cap is at 30 days. Recommended Value: At most [ 15 ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.ui.user_cookie.life_span_in_days'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
