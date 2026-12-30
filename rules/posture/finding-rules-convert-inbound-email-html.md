# Convert Inbound Email HTML

ID: posture/finding-rules-convert-inbound-email-html
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies whether to convert inbound email HTML so images appear in the email HTML body preview. Prerequisite property “glide.email.read.active” will be enabled on activating this property. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.email.inbound.convert_html_inline_attachment_references'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
