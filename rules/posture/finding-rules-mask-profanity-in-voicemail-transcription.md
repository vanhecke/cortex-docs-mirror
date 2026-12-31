# Mask profanity in voicemail transcription
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001502
FType: Mask profanity in voicemail transcription is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mask-profanity-in-voicemail-transcription

## Description

If you turn on this setting, profanity is masked in voicemail transcriptions. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Voicemail policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Mask profanity in voicemail transcription" to select the recommended value. Click on "Save".
