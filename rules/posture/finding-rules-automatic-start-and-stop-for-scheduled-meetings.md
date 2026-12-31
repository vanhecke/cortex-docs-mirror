# Automatic start and stop for scheduled meetings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002456
FType: Automatic start and stop for scheduled meetings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatic-start-and-stop-for-scheduled-meetings

## Description

Automatic start and stop for scheduled meetings. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal as an admin. Go to Room Management > Zoom Rooms. Choose the location (account, location, floor, or room) you want to configure. Click Edit for the specific room or Account Settings for the account. Go to the Meeting tab. Toggle Automatic start scheduled meetings and/or Automatic stop scheduled meetings.
