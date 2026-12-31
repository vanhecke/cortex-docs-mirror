# Sensitive content in team folders shared externally
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000935
FType: Sensitive content in team folders shared externally monitoring is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/sensitive-content-in-team-folders-shared-externally

## Description

This alert is triggered when a team member shared a file that contains sensitive information. Recommended Value: Should be equal to [ on ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Alerts policies' menu from left menu bar. Select suggested value for 'Sensitive content in team folders shared externally' switch button. Click on 'Save' button.
