# Record an event
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001545
FType: Record an event is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/record-an-event

## Description

This setting controls whether the event is recorded. Read more about live event recording policies in Microsoft Teams. Recommended Value: Should be equal to [ UserOverride ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Live events policies". Click on "Global (Org-wide default)" policy. From the dropdown "Record an event" select the recommended value. Click on "Save".
