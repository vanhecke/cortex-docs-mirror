# Email Spam Scoring and Filtering

ID: posture/finding-rules-email-spam-scoring-and-filtering
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Adds header to each message that can be used for filtering within the instance. Note: Please make sure prerequisite properties “glide.email.read.active” is set to true and “glide.pop3.ignore_headers” is defined. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'com.glide.email_filter'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
