# XMLdoc/XMLUtil entity validation with whitelist

ID: posture/finding-rules-xmldoc-xmlutil-entity-validation-with-whitelist
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable processing, using XMLDocument2, of external entities that are inclusion listed. Note: Please activate prerequisite property “XML External Entity Processing - Whitelist” before activating this property. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.xml.entity.whitelist.enabled'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
