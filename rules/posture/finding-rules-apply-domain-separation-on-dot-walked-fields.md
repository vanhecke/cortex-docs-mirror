# Apply Domain Separation on Dot Walked Fields

ID: posture/finding-rules-apply-domain-separation-on-dot-walked-fields
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This property controls whether join queries are given domain separated conditions or not, in order to ensure they apply domain separation functionality for dot walked fields. If "glide.sys.domain.include_domain_condition_on_join" is not set to the recommended value of "true" on an instance using domain separation, then sensitive information could be disclosed that is not to be shared with a specific domain. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.sys.domain.include_domain_condition_on_join'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
