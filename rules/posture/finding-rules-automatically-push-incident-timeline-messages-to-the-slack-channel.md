# Automatically push incident timeline messages to the Slack channel.
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000211
FType: Automatically push incident timeline messages to the Slack channel. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatically-push-incident-timeline-messages-to-the-slack-channel

## Description

Mirrors Slack channel messages into the Datadog incident timeline so all Slack discussions are captured in the Incident page. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Enable Slack if not enabled. Toggle to enable. Save.
