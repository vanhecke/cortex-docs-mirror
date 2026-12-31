# Enforce Field Level ACLs in GlideRecordSandbox
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001916
FType: Field Level ACLs in GlideRecordSandbox is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-field-level-acls-in-gliderecordsandbox

## Description

Enforces field level ACLs in GlideRecordSandbox. The context in which this comes into the picture is in places where user can provide script, like in sysparm_query, filters etc. Using these vectors, if "glide.sandbox.fields.check_acl" is not set to the recommended value of "true", then ACL restrictions can be bypassed and allow sensitive data to be read such as sys_user.user_password from an external, public, or internal low privileged user. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.sandbox.fields.check_acl'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
