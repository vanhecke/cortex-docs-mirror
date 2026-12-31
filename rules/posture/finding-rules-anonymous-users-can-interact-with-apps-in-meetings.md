# Anonymous users can interact with apps in meetings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001548
FType: Anonymous users can interact with apps in meetings is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anonymous-users-can-interact-with-apps-in-meetings

## Description

When On, anonymous participants can interact with apps in Teams meetings as long as the app is enabled in a Teams apps permission policy. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting settings". Scroll down to "Participants" section and expand by clicking on it. Toggle the "Anonymous users can interact with apps in meetings" to recommended value. Click on "Save".
