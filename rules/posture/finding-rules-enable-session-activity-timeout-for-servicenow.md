# Enable session activity timeout for ServiceNow
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000427
FType: Session activity timeout for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-session-activity-timeout-for-servicenow

## Description

Configure session activity timeouts in ServiceNow to log users out after a period of inactivity, improving security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.ui.session_timeout' as 60 or below. For setting ServiceNow properties, see Add system property documentation.
