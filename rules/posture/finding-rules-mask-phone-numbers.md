# Mask phone numbers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001499
FType: Mask phone numbers is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mask-phone-numbers

## Description

When On, meeting participants outside the meeting organizer's org can't see the full phone number. Recommended Value: Should be equal to [ MaskedForExternalUsers ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Conference bridges". Click on "Bridge settings". Use the dropdown "Mask phone numbers" to select the recommended value. Click on "Apply".
