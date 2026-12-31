# XML External Entity Processing - Whitelist
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001785
FType: XML External Entity Processing - Whitelist is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/xml-external-entity-processing-whitelist

## Description

Create a listing of comma-delimited FQDN, which are the only URLs that can be reached using XML Entity processing. Example: http://java.sun.com/j2ee/dtds/. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.xml.entity.whitelist'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
