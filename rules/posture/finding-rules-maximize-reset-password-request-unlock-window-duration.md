# Maximize Reset Password Request Unlock Window Duration

ID: posture/finding-rules-maximize-reset-password-request-unlock-window-duration
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

It denotes the time period in minutes that a user must wait after successfully resetting the password to reset the password again. Recommended Value: At least [ 1440 ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'password_reset.request.unlock_window'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
