# Participants can use video effects
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001573
FType: Participants can use video effects is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/participants-can-use-video-effects

## Description

Controls if participants can customize their camera feed with video background images and filters. Recommended Value: Should be equal to [ BlurAndDefaultBackgrounds ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Audio & video" section and click to expand. Use the dropdown "Participants can use video effects" to select the recommended value. Click on "Save".
