# Allowed webinar types for recording
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001531
FType: Allowed webinar types for recording is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allowed-webinar-types-for-recording

## Description

When On, organizers can publish any webinar recordings. Recommended Value: Should be equal to [ InviteOnly ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Events policies". Click on "Global (Org-wide default)" policy. From the dropdown "Allowed webinar types for recordings" select "Invite Only". Click on "Save".
