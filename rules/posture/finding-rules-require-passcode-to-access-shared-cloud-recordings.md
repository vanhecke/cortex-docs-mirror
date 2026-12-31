# Require passcode to access shared cloud recordings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002293
FType: Passcode to access shared cloud recordings is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-passcode-to-access-shared-cloud-recordings

## Description

Passcode protection will be enforced for shared cloud recordings. A random passcode will be generated which can be modified by the users. This setting is applicable for newly generated recordings only. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Recording tab In the schedule meeting section toggle the switch for 'Require passcode to access shared cloud recordings' to on. Click enable on the pop-up that appears.
