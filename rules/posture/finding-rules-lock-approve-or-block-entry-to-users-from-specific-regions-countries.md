# Lock: Approve or block entry to users from specific regions/countries
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002315
FType: Approve or block entry to users from specific regions/countries is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-approve-or-block-entry-to-users-from-specific-regions-countries

## Description

Lock setting 'Approve or block entry to users from specific regions/countries' to prevent subusers from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section click on the lock button next to 'Approve or block entry for users from specific countries/regions.' Click lock on the pop-up that appears.
