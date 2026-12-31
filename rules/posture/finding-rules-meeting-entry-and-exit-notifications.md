# Meeting entry and exit notifications
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001500
FType: Meeting entry and exit notifications is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/meeting-entry-and-exit-notifications

## Description

When On, users who have already joined the meeting are notified when someone enters or leaves the meeting. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Conference bridges". Click on "Bridge settings". Toggle the switch "Meeting entry and exit notifications" to select the recommended value. Click on "Apply".
