# Allow Proxy Logins
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: QUALTRICS_ORGANIZATION
FID: 160001681
FType: Allow Proxy Logins is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-proxy-logins

## Description

Proxy logins allow users with privileged accounts to log into different user accounts on this brand through the 'Users' section. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Security' tab. Select a suggested value for the checkbox against 'Allow Proxy Logins'. Click on the 'Save Security Settings' button.
