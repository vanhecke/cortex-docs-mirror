# Ensure Archive Table ACLs are Checked
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001903
FType: Archive Table ACLs are Checked is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-archive-table-acls-are-checked

## Description

When the property is set to true, any active 'read' ACLs on archive tables will be honored. If no active 'read' ACLs exist or the property is set to false, the original table's (table from which data was archived) ACLs will apply to the archive table. Note: only read ACLs are supported on archive tables. Other operations on archive tables are governed internally via an Access Handler. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.security.enable_archive_table_acls'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
