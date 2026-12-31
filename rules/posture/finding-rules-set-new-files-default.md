# Set new files default
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000917
FType: Let members add outside folders to their Dropbox is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-new-files-default

## Description

Choose a default for files added on dropbox.com. Online-only saves space for teams with large files. Local keeps files available offline. Members can change this setting. Recommended Value: Should be equal to [ Online-only ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Sync' option under 'Content' section. Select suggested value for 'Set new files default' dropdown. Click on 'Save' button.
