# Lock: Only authenticated users can join meetings from Web client
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002314
FType: Only authenticated users can join meetings from Web client is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-only-authenticated-users-can-join-meetings-from-web-client

## Description

Lock setting 'Only authenticated users can join meetings from Web client:' to prevent subusers from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section click on the lock button next to 'Only authenticated users can join meetings from Web client.' Click lock on the pop-up that appears.
