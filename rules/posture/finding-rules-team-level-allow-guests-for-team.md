# Team Level: Allow Guests for team
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001248
FType: Allow Guests for team is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-level-allow-guests-for-team

## Description

This setting allows to manage guests permissions on the team. Recommended Value: Should be equal to [ Don't allow ]

## Remediation

Remediation Instructions: Log into the application. Click on your 'Profile icon' in the top-right corner. Select 'Profile' option from the dropdown menu. Click on 'Teams' from the left menu and select the Team. Click on the team name and the expand the right sidebar panel. Click on the 'Settings' tab. Toggle the 'Allow guests' option as per the suggested value.
