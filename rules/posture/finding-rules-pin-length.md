# PIN length
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001501
FType: PIN length is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/pin-length

## Description

When On, if organizers can't join their meeting using the Teams app, the PIN they use to start their meeting is five numbers long. Recommended Value: Should be equal to [ 6 ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Conference bridges". Click on "Bridge settings". Use the dropdown "PIN length" to select the recommended value. Click on "Apply".
