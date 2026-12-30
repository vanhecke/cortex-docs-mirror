# Disable Secure Cookie Debugging

ID: posture/finding-rules-disable-secure-cookie-debugging
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If "glide.secure_cookie.debug" is not set to the default value of "false", then debug messages in the SecureUserCookie and Cookie class are logged in localhost log. this could lead to sensitive information disclosure. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.secure_cookie.debug'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
