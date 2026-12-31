# Team selective sync
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000919
FType: Idle session length is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-selective-sync

## Description

When a team member is added to a team folder or team space, all folders shared with them automatically sync to their computer’s hard drive. However, admins can set specific folders not to automatically sync using team selective sync. Recommended Value: Should be equal to [ On ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Sync' option under 'Content' section. Select suggested value for 'Team selective sync' switch button. Click on 'Save' button.
