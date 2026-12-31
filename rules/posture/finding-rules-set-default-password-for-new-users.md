# Set default password for new users
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002425
FType: Default password for new users is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-default-password-for-new-users

## Description

If true, administrators can activate users with a single default passcode when adding users. This activates added users immediately without waiting for them to set their own passcode. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us as an admin, then User Management > Users > Add Users. Check the box next to "Assign users a default password". Enter the default password.
