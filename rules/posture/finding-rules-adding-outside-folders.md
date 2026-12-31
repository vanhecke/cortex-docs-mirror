# Adding outside folders
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000921
FType: Number of Team Admins is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/adding-outside-folders

## Description

When this setting is on, team members can add editable folders created by people outside of this Dropbox team. By turning this setting off, team members can’t add editable folders created by people outside of this Dropbox team. Turning this setting off doesn’t affect folders that members are invited to view. Recommended Value: Should be equal to [ Off ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Sharing' option under 'Content' section. Select suggested value for 'Adding outside folders' switch button. Click on 'Save' button.
