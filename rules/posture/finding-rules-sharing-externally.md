# Sharing Externally
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000900
FType: Sensitive content in team folders shared externally is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sharing-externally

## Description

Limit who your members can invite to files and folders. Keep in mind this setting doesn’t affect existing access. By turning this off, your team will lose access to any files inside of Replay until this setting is turned back on. Turning it off will not turn off any existing Replay links. Recommended Value: Should be one of these values: [ Off (Team Only) ], [ On (Team + approved) ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Sharing' option under 'Content' section. Select suggested value for 'Sharing externally' dropdown. Click on 'Save' button.
