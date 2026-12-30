# Maximize Reset Password Request Retry Window Duration

ID: posture/finding-rules-maximize-reset-password-request-retry-window-duration
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Denotes the length of time in minutes before the count for password attempts refreshes from the last request before the retry count is reset to zero. Recommended Value: At least [ 1440 ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'password_reset.request.retry_window'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
