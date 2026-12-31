# Allow or prevent members from deleting files permanently
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000922
FType: Members can invite people to the team is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-or-prevent-members-from-deleting-files-permanently

## Description

This lets members delete content from the company account permanently. This setting doesn’t apply to Dash, Transfer, signature request, video project, multimedia review, screen capture, or tracked links. Recommended Value: Should be equal to [ Off ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Deletion' option under 'Content' section. Select suggested value for 'Permanent delete' switch button. Click on 'Save' button.
