# Require participant agreement for recording, transcription, and Copilot
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001579
FType: Participant agreement for recording, transcription, and Copilot is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-participant-agreement-for-recording-transcription-and-copilot

## Description

When this is on, participants must agree to be recorded and transcribed, and to have their audio and video processed. Participants' audio, video, and content sharing are turned off until they agree to be included in the recording and transcript. Recommended Value: Should be equal to [ Enabled ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Recording join & transcription" section and click to expand. Toggle the switch "Require participant agreement for recording, transcription, and Copilot" to select the recommended value. Click on "Save".
