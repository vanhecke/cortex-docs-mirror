# Who can admit from the lobby
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001584
FType: Who can admit from the lobby is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-can-admit-from-the-lobby

## Description

Controls who can admit a user from the lobby. This sets the default value of who can admit from the lobby. Organizers and co-organizers can change this when they set up Teams meetings. Recommended Value: Should be equal to [ OrganizerAndCoOrganizersOnly ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting join & lobby" section and click to expand. Use the dropdown "Who can admit from the lobby" to select the recommended value. Click on "Save".
