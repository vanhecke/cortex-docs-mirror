# Clear step-up
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE
FID: 160000801
FType: Clear step-up is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/clear-step-up

## Description

Allow admins with the Help Desk role to clear a user's stepped-up authentication. Do not allow admins with the Help Desk role to clear a user's stepped-up authentication. Recommended Value: Should be equal to [ Do not allow admins with the Help Desk role to clear a user's stepped-up authentication ]

## Remediation

Remediation Instructions: Log in to the Cisco Admin Portal. Click on Settings. Click on Admin Role Permissions. Go to Clear Step-Up. Do not allow admins with the Help Desk role to clear a user's stepped-up authentication.
