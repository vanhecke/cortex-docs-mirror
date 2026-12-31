# Public - Users can share dashboards with anyone on the internet
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000244
FType: Public – Users can share dashboards with anyone on the internet is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/public-users-can-share-dashboards-with-anyone-on-the-internet

## Description

Users can share dashboards with anyone on the internet. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Navigate to Organization settings. Click on Public Sharing. In the Settings Tab > Shared Dashboards > Enable. You will see a dropdown, toggle Public to enable.
