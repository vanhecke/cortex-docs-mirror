# Use of Secure Insert Multiple Operation within Import Set API

ID: posture/finding-rules-use-of-secure-insert-multiple-operation-within-import-set-api
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Optimize the import set insert multiple API performance by using the GlideRecord to save data. When the parameter is set, it requires integration users to have import_transfomer role to access the API. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.update_set.remote.check_host'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
