# Enable Antivirus Scan

ID: posture/finding-rules-enable-antivirus-scan
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If "com.glide.snap.enable_scan" is not set to the recommended value of "true", then antivirus scanning is disabled and users may download malicious files leading to desktop and session compromise. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.snap.enable_scan'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
