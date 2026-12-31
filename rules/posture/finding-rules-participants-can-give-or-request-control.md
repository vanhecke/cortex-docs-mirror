# Participants can give or request control
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001454
FType: Participants can give or request control is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/participants-can-give-or-request-control

## Description

Controls whether the user can give control of the shared desktop or window to other meeting participants. This setting isn't supported if either user is in Teams in a browser. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Meeting Policies'. Click on 'Global (Org-wide default)' policy name. Navigate to 'Content Sharing' section. Toggle the 'Participants can give or request control' to suggested value. Click on 'Save' button.
