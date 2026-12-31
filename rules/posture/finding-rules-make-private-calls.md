# Make private calls
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001466
FType: Make private calls is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/make-private-calls

## Description

This setting controls all calling capabilities in Teams. Turn off this setting to turn off all calling functionality in Teams. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Calling policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Make private calls' to suggested value. Click on 'Save' button.
