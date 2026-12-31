# Default expiration time
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001562
FType: Default expiration time is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/default-expiration-time

## Description

The default expiration time for new meeting recordings. From 1 to 99,999 days. Recordings automatically expire must also be turned On. Recommended Value: At least [ 30 ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Recording & transcription" section and click to expand. Input the recommended value in "Default expiration time" text box. Click on "Save".
