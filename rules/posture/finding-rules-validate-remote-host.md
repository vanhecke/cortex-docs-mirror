# Validate Remote Host
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001825
FType: Validate Remote Host is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/validate-remote-host

## Description

If "glide.update_set.remote.check_host" is not set to the recommended value of "true", then the Team Development Remote Instance test feature will allow an internal network port scan by providing positive/negative error messages. Using this method it is possible to enumerate all open ports on a given host, and in some cases pull response data leading to information leak or unauthorized data access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.update_set.remote.check_host'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
