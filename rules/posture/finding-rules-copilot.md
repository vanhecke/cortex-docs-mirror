# Copilot
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001561
FType: Copilot is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/copilot

## Description

When organizers with this policy create meetings, the default value for Copilot in their meeting options is During and after the meeting. This option is enforced; organizers can't change this value. Recommended Value: Should be equal to [ EnabledWithTranscript ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Recording & transcription" section and click to expand. From the dropdown "Copilot" select the recommended value. Click on "Save".
