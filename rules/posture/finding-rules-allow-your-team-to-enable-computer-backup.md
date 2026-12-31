# Allow your team to enable computer backup?
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000929
FType: Allow your team to enable computer backup? is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-your-team-to-enable-computer-backup

## Description

This gives members the option to automatically back up folders on their computer. Everyone will get their own My Mac or My PC folder that isn’t shared with the rest of the team. Recommended Value: Should be equal to [ Off ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Device backups' option under 'Additional settings' section. Select suggested value for 'Allow your team to enable computer backup?' switch button. Click on 'Save' button.
