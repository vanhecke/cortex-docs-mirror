# Teams and Skype for Business users in external organizations
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001448
FType: Teams and Skype for Business users in external organizations is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/teams-and-skype-for-business-users-in-external-organizations

## Description

Determines which external domains your Teams users can communicate with (chat, call, meet). By default all domains allowed. You can instead allow only specific domains or block specific domains. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Users' from left panel. Click on 'External access'. Navigate to the 'Teams and Skype for Business users in external organizations' section. Select suggested value from the options listed in 'Choose which external domains your users have access to' dropdown list. Click on the 'Save' button.
