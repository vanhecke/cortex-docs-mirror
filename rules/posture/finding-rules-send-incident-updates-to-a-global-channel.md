# Send incident updates to a global channel
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000214
FType: Send incident updates to a global channel is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/send-incident-updates-to-a-global-channel

## Description

Announces new incidents, and updates to title, status, and severity. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Go to General Incidents > Integrations. Toggle Send incident updates to a global channel and enter the workspace and channel. Save.
