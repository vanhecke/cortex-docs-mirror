# People in my organization can communicate with Skype users
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001450
FType: People in my organization can communicate with Skype users is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/people-in-my-organization-can-communicate-with-skype-users

## Description

Enable chat and calling between Teams users and Skype (consumer Skype) users. Teams users can search for and message/call Skype users if enabled. Not available for GCC clouds. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Users' from left panel. Click on 'External access'. Navigate to the 'Skype users' section. Toggle the 'Allow users in my organization to communicate with Skype users' to suggested value. Click on the 'Save' button.
