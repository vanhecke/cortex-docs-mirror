# Lock: Allow users to add contacts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002322
FType: Allow users to add contacts is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-allow-users-to-add-contacts

## Description

Lock setting 'Allow users to add contacts' to prevent sub-users from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the General tab In the profile and contacts section click on the lock button next to 'Allow users to add contacts.' Click lock on the pop-up that appears.
