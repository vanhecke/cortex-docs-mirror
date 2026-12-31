# Embed passcode in invite link for one-click join
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002281
FType: Embed passcode in invite link for one-click join is not encrypted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/embed-passcode-in-invite-link-for-one-click-join

## Description

Meeting passcode will be encrypted and included in the invite link to allow participants to join with just one click without having to enter the passcode. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section toggle the switch for 'Embed passcode in invite link for one-click join' to on. Click enable on the pop-up that appears.
