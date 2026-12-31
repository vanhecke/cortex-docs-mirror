# Disable Raw Database Query Execution
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001874
FType: Raw Database Query Execution is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-raw-database-query-execution

## Description

This property allows a user to perform raw SQL queries on the database which can give access to tables and data outside of GlideRecord restrictions. If "glide.db.allow_unsafe_dbi_execute_sql" is not set to the recommended value of "false", then this allows calling dbi.executeStatement() from a Glide Scriptable. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.db.allow_unsafe_dbi_execute_sql'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
