# Disable MultiSSO Debugging

ID: posture/finding-rules-disable-multisso-debugging
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This property controls debug logging for multisso. If "glide.authenticate.multisso.debug" is not set to the recommended value of "false", then MultiSSO debug is enabled which could lead to unintended sensitive information leak. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.authenticate.multisso.debug'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
