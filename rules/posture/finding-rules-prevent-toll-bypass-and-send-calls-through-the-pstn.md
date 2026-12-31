# Prevent toll bypass and send calls through the PSTN
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001472
FType: Toll bypass and send calls through the PSTN is not prevented
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/prevent-toll-bypass-and-send-calls-through-the-pstn

## Description

Turn on this setting to send calls through the PSTN and incur charges rather than sending them through the network and bypassing the tolls. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Calling policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Prevent toll bypass and send calls through the PSTN' to suggested value. Click on 'Save' button.
