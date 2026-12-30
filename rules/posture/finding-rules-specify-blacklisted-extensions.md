# Specify Blacklisted Extensions

ID: posture/finding-rules-specify-blacklisted-extensions
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Create a comma-delimited list of restricted uploadable file extension types. Prerequisite property “Enable Blacklist for Attachments” will be enabled on activating this property. Recommended Value: Should not be equal to [ ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.attachment.blacklisted.extensions'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
