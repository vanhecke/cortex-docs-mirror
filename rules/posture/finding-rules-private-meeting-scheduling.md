# Private meeting scheduling
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001577
FType: Private meeting scheduling is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/private-meeting-scheduling

## Description

When On, meeting organizers allow users to schedule private meetings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting scheduling" section and click to expand. Toggle the switch "Private meeting scheduling" to select the recommended value. Click on "Save".
