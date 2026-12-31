# Anonymous users can join a meeting
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001549
FType: Anonymous users can join a meeting is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anonymous-users-can-join-a-meeting-microsoft-teams-tenant-6e78b7aa-b911-4b3d-b328-4e34b359744d

## Description

This setting will be removed in the future. We recommend leaving this setting On and using the Anonymous users can join a meeting user level meeting policy control to allow or prevent anonymous meeting join instead. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting settings". Scroll down to "Participants" section and expand by clicking on it. Toggle the "Anonymous users can join a meeting" to recommended value. Click on "Save".
