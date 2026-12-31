# Shared voicemail greeting for call overflow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001613
FType: Shared voicemail greeting for call overflow is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/shared-voicemail-greeting-for-call-overflow

## Description

When this setting is turned On, authorized users can update the shared voicemail greeting for a call overflow for a call queue. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Voice application policies". Click on "Global (Org-wide default)" policy. Scroll to "Call queues" section and click to expand. Use the toggle "Shared voicemail greeting for call overflow" to select the recommended value. Click on "Save".
