# Embed – Users can embed dashboards on specified domains
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000245
FType: Embed – Users can embed dashboards on specified domains is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/embed-users-can-embed-dashboards-on-specified-domains

## Description

Users can embed dashboards on specified domains. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Click on Public Sharing. In the Settings Tab > Shared Dashboards > Enable. You will see a dropdown, toggle Embed to enable.
