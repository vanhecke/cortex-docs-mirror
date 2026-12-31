# Require a passcode for Personal Meeting ID (PMI)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002280
FType: Passcode for Personal Meeting ID (PMI) is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-a-passcode-for-personal-meeting-id-pmi

## Description

All Personal Meeting ID (PMI) meetings that users can join via client, or room systems will be passcode-protected. Recommended Value: Should be equal to [ all ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section toggle the switch for 'Personal Meeting ID (PMI) Passcode' to on. Click enable on the pop-up that appears.
