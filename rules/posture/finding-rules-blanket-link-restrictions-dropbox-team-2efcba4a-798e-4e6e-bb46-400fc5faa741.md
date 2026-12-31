# Blanket link restrictions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000901
FType: Mass data move is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/blanket-link-restrictions-dropbox-team-2efcba4a-798e-4e6e-bb46-400fc5faa741

## Description

If you’re an admin on a Dropbox team, you can manage link access to your team’s shared folders and subfolders. Enabling link restrictions prevents Dropbox users who haven’t been added to a shared folder from accessing that folder via link. This overrides individual folder sharing settings. Recommended Value: Should be equal to [ On ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Sharing' option under 'Content' section. Select suggested value for 'Blanket link restrictions' switch button. Click on 'Save' button.
