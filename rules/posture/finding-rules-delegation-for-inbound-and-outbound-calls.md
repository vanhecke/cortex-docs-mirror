# Delegation for inbound and outbound calls
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001465
FType: Delegation for inbound and outbound calls is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/delegation-for-inbound-and-outbound-calls

## Description

This setting enables inbound calls to be routed to delegates, allowing delegates to make outbound calls on behalf of the users for whom they have delegated permissions. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Voice' from left panel. Click on 'Calling policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Delegation for inbound and outbound calls' to suggested value. Click on 'Save' button.
