# Organization level: Idle session timeout (Automatically sign out inactive users)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001276
FType: Idle session timeout (Automatically sign out inactive users) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-idle-session-timeout-automatically-sign-out-inactive-users

## Description

Session timeout feature allows you to set up a limit on how long your end-users are allowed to be inactive. The setting affects all members and guests. If the user session hits the limit and expires, they are automatically logged off their Miro profile and will need to authorize again before accessing the Enterprise data. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Authentication' section under Security settings. Scroll down to the 'Idle session timeout' section. Toggle the 'Idle session timeout' option as per the suggested value.
