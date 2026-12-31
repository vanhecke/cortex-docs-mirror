# Lock: Require passcode to access shared cloud recordings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002319
FType: Require passcode to access shared cloud recordings is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-require-passcode-to-access-shared-cloud-recordings

## Description

Lock setting 'Require passcode to access shared cloud recordings' to prevent subusers from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Recording tab In the schedule meeting section click on the lock button next to 'Require passcode to access shared cloud recordings.' Click lock on the pop-up that appears.
