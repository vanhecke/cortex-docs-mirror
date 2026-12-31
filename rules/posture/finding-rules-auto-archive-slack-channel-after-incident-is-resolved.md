# Auto archive Slack channel after incident is resolved
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000216
FType: Auto archive Slack channel after incident is resolved is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/auto-archive-slack-channel-after-incident-is-resolved

## Description

Automatically archives the incident-specific Slack channel following resolution to reduce noise. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Enable Slack if not enabled. Toggle to enable. Save.
