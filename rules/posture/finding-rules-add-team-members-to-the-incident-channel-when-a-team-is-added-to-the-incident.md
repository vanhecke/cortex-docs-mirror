# Add team members to the incident channel when a team is added to the incident
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000212
FType: Add team members to the incident channel when a team is added to the incident is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/add-team-members-to-the-incident-channel-when-a-team-is-added-to-the-incident

## Description

This feature is an integration with the Datadog teams product and automatically adds members based on the emails in Datadog teams. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to Incidents > Settings. Go to General Incidents > Integrations. Under Slack toggle Add team members to the incident channel when a team is added to the incident to enable.
