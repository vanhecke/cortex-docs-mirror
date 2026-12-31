# People in my organization can communicate with accounts in trial Teams tenant
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001617
FType: People in my organization can communicate with accounts in trial Teams tenant is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/people-in-my-organization-can-communicate-with-accounts-in-trial-teams-tenant

## Description

When set to 'Blocked', all external access with users from Teams subscriptions that contain only trial licenses will be blocked. This means users from these trial-only tenants will not be able to reach to your users via chats, Teams calls, and meetings (using the users authenticated identity) and your users will not be able to reach users in these trial-only tenants. If this setting is set to "Blocked", users from the trial-only tenant will also be removed from existing chats. Recommended Value: Should be equal to [ Blocked ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click on "External access" and go to "Organization settings" tab. Toggle the "People in my organization can communicate with accounts in trial Teams tenant" switch to recommended value. Click on "Save".
