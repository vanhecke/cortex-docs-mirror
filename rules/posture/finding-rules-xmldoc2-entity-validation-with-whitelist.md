# XMLdoc2 entity validation with whitelist
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001743
FType: XMLdoc2 entity validation with whitelist is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/xmldoc2-entity-validation-with-whitelist

## Description

Enables the validation of external entity, and only allows processing of inclusion list ones. Note: Please activate prerequisite property “XML External Entity Processing - Whitelist” before activating this property. Prerequisite property "XMLdoc/XMLUtil entity validation with whitelist" will be enabled on activating this property. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.stax.whitelist_enabled'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
