# Maximum voicemail recording length (seconds)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001503
FType: Maximum voicemail recording length (seconds) is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-voicemail-recording-length-seconds

## Description

The maximum length of a voicemail. This length must be between 30 and 600 seconds. Recommended Value: Should be equal to [ 300 ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Voicemail policies". Click on "Global (Org-wide default)" policy. Use the slider "Maximum voicemail recording length (seconds)" to select the recommended value. Click on "Save".
