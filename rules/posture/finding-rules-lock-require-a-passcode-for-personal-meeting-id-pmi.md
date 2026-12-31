# Lock: Require a passcode for Personal Meeting ID (PMI)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002309
FType: Require a passcode for Personal Meeting ID (PMI) is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-require-a-passcode-for-personal-meeting-id-pmi

## Description

Lock setting 'Require a passcode for Personal Meeting ID (PMI)' to prevent subusers from changing. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section click on the lock button next to 'Personal Meeting ID (PMI) Passcode.' Click lock on the pop-up that appears.
