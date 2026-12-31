# Setting Entity Expansion Threshold
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001759
FType: Setting Entity Expansion Threshold is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/setting-entity-expansion-threshold

## Description

Change the maximum entity expansion limit to a significantly smaller number. Note: 3000 is the default minimum imposed by ServiceNow platform which is considered to be a safe threshold. Recommended Value: Should be equal to [ 3000 ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.xmlutil.max_entity_expansion'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
