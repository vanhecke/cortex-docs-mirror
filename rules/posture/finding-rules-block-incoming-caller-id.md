# Block incoming caller ID
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001496
FType: Incoming caller ID is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-incoming-caller-id

## Description

Turn on this setting to block the caller ID of incoming calls from being displayed. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Caller ID policies". Click on "Global (Org-wide default)" policy. Toggle the "Block incoming caller ID" to recommended value. Click on "Save".
