# Deny Unauthorized Access to Request Items
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001864
FType: Deny Unauthorized Access to Request Items is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/deny-unauthorized-access-to-request-items

## Description

This property defines a default behavior for the "retrieveAddress" API. When there are no roles given in property "glide.sc.req_for.roles", the Client Callable Script Include 'ScriptServiceCatalogGetLocation' can be called by any unprivileged logged-in user and can retrieve the address of any other users in the system. If "glide.sc.req_for.roles.default" is not set to the recommended value of "deny" (allow) and the value of glide.sc.req_for.roles is empty, then any user can request items for other users allowing unauthorized resource access. Recommended Value: Should be equal to [ deny ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.sc.req_for.roles.default'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
