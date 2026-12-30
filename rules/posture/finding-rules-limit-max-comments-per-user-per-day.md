# Limit Max Comments Per User Per Day

ID: posture/finding-rules-limit-max-comments-per-user-per-day
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Maximum social qa comments per user per day. No value defined means no restriction is applied. Recommended Value: At most [ 500 ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'sn_kb_social_qa.max_comments_per_user_daily'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
