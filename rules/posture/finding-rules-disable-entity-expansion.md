# Disable Entity Expansion
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001758
FType: Entity Expansion is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-entity-expansion

## Description

If customizations use a XMLDocument2 parser, use the following system properties to enable external entity validation. Note: Please activate prerequisite property “XML External Entity Processing - Whitelist” before activating this property. Prerequisite properties "XMLdoc/XMLUtil entity validation with whitelist" and "XMLdoc2 entity validation with whitelist" will be enabled on activating this property. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.stax.allow_entity_resolution'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
