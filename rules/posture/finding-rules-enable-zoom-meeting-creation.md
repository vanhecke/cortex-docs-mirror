# Enable Zoom meeting creation
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000217
FType: Zoom meeting creation is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-zoom-meeting-creation

## Description

Enables toggles to create a Zoom meeting when an incident meets defined criteria and automatically bookmarks it in the channel. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Enable Zoom meeting creation if not enabled. Toggle to enable. Save.
