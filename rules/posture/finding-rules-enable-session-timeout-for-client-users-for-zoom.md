# Enable session timeout for client users for Zoom
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-session-timeout-for-client-users-for-zoom

## Description

Set session timeouts for Zoom client users to automatically log them out after inactivity, reducing unauthorized access risks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Sign in to the Zoom Dashboard In the navigation menu, click Advanced, then Security. Enable Set period for inactivity on Zoom client (minutes) with maximum value of 120 minutes. Click ‘Save’ to confirm.
