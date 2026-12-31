# Users can edit call answering rules
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001505
FType: Users can edit call answering rules is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-can-edit-call-answering-rules

## Description

This setting controls whether the user is allowed to configure voicemail call answering rules in Microsoft Teams. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Voicemail policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Users can edit call answering rules" to select the recommended value. Click on "Save".
