# Agent auto-update notifications: AD Agent
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000096
FType: AD Agent is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/agent-auto-update-notifications-ad-agent

## Description

Super Org admins, read-only admins, mobile admins, and app admins receive automatic agent auto-update email notifications by default. Dozens of email notifications could potentially be sent daily; to reduce the number, these admins can unsubscribe from agent auto-update email notifications. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to the Okta Admin Console with the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" and then go to Global notifications. Checkbox Agent auto-update notifications: AD Agent. Click "Save".
