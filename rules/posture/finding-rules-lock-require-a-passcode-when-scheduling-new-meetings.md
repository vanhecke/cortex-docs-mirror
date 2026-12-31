# Lock: Require a passcode when scheduling new meetings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002308
FType: Require a passcode when scheduling new meetings is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-require-a-passcode-when-scheduling-new-meetings

## Description

Lock setting 'Require a passcode when scheduling new meetings' to prevent subusers from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section click on the lock button next to 'Meeting Passcode.' Click lock on the pop-up that appears.
