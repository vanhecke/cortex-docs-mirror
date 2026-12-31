# Team Level: Default board sharing settings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001256
FType: Default board sharing settings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-level-default-board-sharing-settings

## Description

This setting will allow you to select default sharing settings for all newly created boards within this team. Board Owners and Editors can change the setting for their individual boards. Recommended Value: Should be equal to [ Only Board Owners can access ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. Click on the 'Teams' menu from the left panel. Click on the team name and the expand the right sidebar panel. Navigate to the 'Settings' tab section. Click on the 'Settings' tab and scroll down to the 'Default board sharing settings' section. Select the option as per the suggested value for the 'Default board sharing settings'
