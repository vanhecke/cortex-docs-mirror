# Turn Off Verbose SQL Error Messages for Import Processor
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001820
FType: Turn Off Verbose SQL Error Messages for Import Processor is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-off-verbose-sql-error-messages-for-import-processor

## Description

If this property is false a verbose SQL error message is returned, potentially causing sensitive information disclosure. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.import.error_message.generic'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
