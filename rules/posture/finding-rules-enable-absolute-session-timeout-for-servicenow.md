# Enable absolute session timeout for ServiceNow
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000429
FType: Absolute session timeout for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-absolute-session-timeout-for-servicenow

## Description

Set an absolute session timeout in ServiceNow to log users out after a fixed duration, regardless of activity. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.ui.user_cookie.max_life_span_in_days' below 180. For setting ServiceNow properties, see Add system property documentation.
