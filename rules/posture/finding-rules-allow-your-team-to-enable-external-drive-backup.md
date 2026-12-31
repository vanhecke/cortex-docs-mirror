# Allow your team to enable external drive backup?
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000930
FType: Allow your team to enable external drive backup? is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-your-team-to-enable-external-drive-backup

## Description

This gives members the option to automatically back up the contents of connected external hard drives. Everyone will get their own Drive Name folder that isn’t shared with the rest of the team. Recommended Value: Should be equal to [ Off ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Device backups' option under 'Additional settings' section. Select suggested value for 'Allow your team to enable external drive backup?' switch button. Click on 'Save' button.
