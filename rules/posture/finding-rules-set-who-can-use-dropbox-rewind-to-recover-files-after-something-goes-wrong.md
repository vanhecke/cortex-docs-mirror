# Set who can use Dropbox Rewind to recover files after something goes wrong
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000924
FType: Who can use Dropbox Rewind to recover files after something goes wrong is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-who-can-use-dropbox-rewind-to-recover-files-after-something-goes-wrong

## Description

Dropbox Rewind is a tool that lets you undo a large number of changes at once. It’s most useful when a major data-loss incident occurs, like if a virus infects your account. Recommended Value: Should be equal to [ Only team admins ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Rewind' option under 'Content' section. Select suggested value for 'Set who can rewind folders' dropdown. Click on 'Save' button.
