# Too many sign-in attempts
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000939
FType: Too many sign-in attempts monitoring is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/too-many-sign-in-attempts

## Description

This alert is triggered when a team member tries to sign in unsuccessfully too many times. Recommended Value: Should be equal to [ on ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Alerts policies' menu from left menu bar. Select suggested value for 'Too many sign-in attempts' switch button. Click on 'Save' button.
