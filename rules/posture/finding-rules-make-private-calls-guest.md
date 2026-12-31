# Make private calls (Guest)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001490
FType: Make private calls (Guest) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/make-private-calls-guest

## Description

Allow guests to make 1:1 calls (VoIP calls) in Teams. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Users' from left panel. Click on 'Guest Access'. Toggle the 'Make private calls' to suggested value. Click on 'Save' button.
