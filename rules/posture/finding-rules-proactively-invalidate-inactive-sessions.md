# Proactively Invalidate Inactive Sessions
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001843
FType: Proactively Invalidate Inactive Sessions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/proactively-invalidate-inactive-sessions

## Description

The Glide Property 'glide.active.session.timeout.invalidate.session' controls if a timeout session is proactively invalidated before the Tomcat container. When this property is not set to 'true', there can be a small interval of time where a timed out session is not invalidated (60+ seconds, depending on queue size). If a session is hijacked, an attacker may be able to utilize a session during this small period of time. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.active.session.timeout.invalidate.session'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
