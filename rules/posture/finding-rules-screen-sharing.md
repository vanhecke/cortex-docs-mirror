# Screen sharing
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001580
FType: Screen sharing is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/screen-sharing

## Description

Controls whether a user is allowed to share a desktop and a window in a Teams meeting. Read more on how to Configure desktop sharing in Microsoft Teams. Recommended Value: Should be equal to [ Disabled ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Content sharing" section and click to expand. Use the dropdown "Screen sharing" to select the recommended value. Click on "Save".
