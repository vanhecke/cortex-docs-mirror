# Minimize Reset Password Request Max Attempts Window Duration

ID: posture/finding-rules-minimize-reset-password-request-max-attempts-window-duration
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Number of minutes a user needs to wait for resetting/changing password after exceeding the maximum allowed unsuccessful attempts. Recommended Value: At most [ 1440 ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'password_reset.request.max_attempt_window'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
