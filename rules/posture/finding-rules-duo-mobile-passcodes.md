# Duo Mobile Passcodes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000845
FType: Duo Mobile Passcodes is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/duo-mobile-passcodes

## Description

Generates one-time codes in app; useful backup but less secure than push or hardware tokens. Cannot be disabled if recently used to log in to prevent lockout. To disable, log out and authenticate with a different method first. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Find the option labeled Duo Mobile Passcodes. To enable, check the box;. Click Save.
