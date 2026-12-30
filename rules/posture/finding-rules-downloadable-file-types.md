# Downloadable File Types

ID: posture/finding-rules-downloadable-file-types
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Creates a comma-delimited list of restricted downloadable file types. The specified files types are the only ones that can be downloaded as static content from an instance. Recommended Value: Should not be equal to [ ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.ui.strict_customer_uploaded_content_types'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
