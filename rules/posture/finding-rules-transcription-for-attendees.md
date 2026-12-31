# Transcription for attendees
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001546
FType: Transcription for attendees is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/transcription-for-attendees

## Description

Turning on this setting enables live event attendees to see live captions and subtitles during the event. This setting can only be applied to events produced in Teams. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Live events policies". Click on "Global (Org-wide default)" policy. Toggle the "Transcription for attendees" to recommended value. Click on "Save".
