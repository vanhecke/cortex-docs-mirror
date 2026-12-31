# Lock: Block users in specific domains from joining meetings and webinars
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002313
FType: Block users in specific domains from joining meetings and webinars is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-block-users-in-specific-domains-from-joining-meetings-and-webinars

## Description

Lock setting 'Block users in specific domains from joining meetings and webinars' to prevent subusers from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section click on the lock button next to 'Block users in specific domains from joining meetings and webinars.' Click lock on the pop-up that appears.
