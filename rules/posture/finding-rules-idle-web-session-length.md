# Idle web session length
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000932
FType: Idle web session length is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-web-session-length

## Description

Allows admins to control how long a team member can stayed logged in without interacting with dropbox.com (for example, 48 hours of inactivity).Web session control helps safeguard access to organization data by allowing admins to control how long team members can be logged into dropbox.com. Recommended Value: Should be one of these values: [ 10 minutes ], [ 30 minutes ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Web session control' option under 'Additional settings' section. Select suggested value for 'Idle session length' dropdown. Click on 'Save' button.
