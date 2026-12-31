# Mass deletion
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000937
FType: Mass deletion monitoring is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mass-deletion

## Description

This alert is triggered when an unusually large amount of data is deleted over a short period. Recommended Value: Should be equal to [ on ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Alerts policies' menu from left menu bar. Select suggested value for 'Mass deletion' switch button. Click on 'Save' button.
