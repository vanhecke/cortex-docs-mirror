# Anonymous users can join a meeting after verifying
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001555
FType: Anonymous users can join a meeting after verifying is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anonymous-users-can-join-a-meeting-after-verifying

## Description

If you select 'By email code', anonymous users can join a Teams meeting, but they must verify their email with a code first. To completely prevent anonymous users from joining meetings, this setting and the 'anonymous users can join a meeting' setting must both be turned off. Recommended Value: Should be equal to [ OneTimePasscode ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting join & lobby" section and click to expand. Use the dropdown "Anonymous users can join a meeting after verifying" to select the recommended value. Click on "Save".
