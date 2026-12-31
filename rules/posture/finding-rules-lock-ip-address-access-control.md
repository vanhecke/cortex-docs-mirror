# Lock: IP address access control
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002318
FType: IP address access control is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-ip-address-access-control

## Description

Lock setting 'IP Address Access Control' to prevent subusers from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Recording tab In the schedule meeting section click on the lock button next to 'IP Address Access Control.' Click lock on the pop-up that appears.
