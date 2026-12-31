# Organization level: Block deactivated users
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001272
FType: Block deactivated users is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-block-deactivated-users

## Description

Deactivated users from managed domains will be blocked from accessing Miro. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Managed domains' section under Security settings. Scroll down to the 'Block deactivated users' section. Toggle the 'Block deactivated users' option as per the suggested value.
