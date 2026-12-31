# Send incident updates to the dedicated Slack channel.
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000213
FType: Send incident updates to the dedicated Slack channel. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/send-incident-updates-to-the-dedicated-slack-channel

## Description

Updates the channel topic and sends a message for updates to state, severity, and responders. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Go to General Incidents > Integrations. Under Slack toggle Send incident updates to the dedicated Slack channel to enable.
