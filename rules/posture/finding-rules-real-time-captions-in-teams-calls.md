# Real-time captions in Teams calls
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001512
FType: Real-time captions in Teams calls is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/real-time-captions-in-teams-calls

## Description

This setting allows you to control whether real-time captions in Teams calls are available for your users. Recommended Value: Should be equal to [ Disabled ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Calling policies". Click on "Global (Org-wide default)" policy. Toggle the "Real-time captions in Teams calls" to recommended value. Click on "Save".
