# Allow Users to Change Their Password
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002259
FType: Allow Users to Change Their Password is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-change-their-password

## Description

Allows users to manage their own passwords in Zendesk. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in as admin. Go to Admin Center → People → Configuration → Settings. Disable if using external password management. Save changes.
