# Approve or block entry to users from specific regions/countries
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002286
FType: Approve or block entry to users from specific regions/countries is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/approve-or-block-entry-to-users-from-specific-regions-countries

## Description

Allow users from specific regions to join your meetings; or block users from specific regions from joining your meetings. Users' region/country is determined by their IP address. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section toggle the switch for 'Approve or block entry for users from specific countries/regions' to off. Click enable on the pop-up that appears.
