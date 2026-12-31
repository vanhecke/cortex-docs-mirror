# Lock: End-to-end (E2EE) encryption for meetings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002307
FType: End-to-end (E2EE) encryption for meetings is not locked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-end-to-end-e2ee-encryption-for-meetings

## Description

Lock setting 'End-to-end (E2EE) encryption for meetings' to prevent subusers from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section click on the lock button next to 'Allow use of end-to-end encryption.' Click lock on the pop-up that appears.
