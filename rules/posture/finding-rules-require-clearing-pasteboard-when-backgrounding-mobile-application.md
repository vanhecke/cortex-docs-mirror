# Require Clearing Pasteboard when Backgrounding Mobile Application

ID: posture/finding-rules-require-clearing-pasteboard-when-backgrounding-mobile-application
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Clears the copy/paste clipboard when the ServiceNow app enters the background. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.sg.clear_pasteboard_when_backgrounded'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
