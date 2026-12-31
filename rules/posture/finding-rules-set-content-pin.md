# Set content PIN
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001487
FType: Content PIN is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-content-pin

## Description

Specifies if Skype for Business users require a content PIN. Recommended Value: Should be equal to [ RequiredOutsideScheduleMeeting ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Team settings'. Select suggested option from 'Set content PIN' dropdown menu. Click on 'Save' button.
