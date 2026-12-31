# Save hard drive space automatically
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000918
FType: Fixed session length is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/save-hard-drive-space-automatically

## Description

Files members don’t use often will become online-only. To turn this on, set your new files default to online-only. Members can change this setting. Recommended Value: Should be equal to [ On ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Sync' option under 'Content' section. Select suggested value for 'Save hard drive space automatically' dropdown. Click on 'Save' button.
