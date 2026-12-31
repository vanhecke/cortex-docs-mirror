# Translation for transcriptions
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001504
FType: Translation for transcriptions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/translation-for-transcriptions

## Description

Turn on this setting to enable translation for voicemail transcriptions. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Voicemail policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Translation for transcriptions" to select the recommended value. Click on "Save".
