# Block users in specific domains from joining meetings and webinars
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002284
FType: Users in specific domains from joining meetings and webinars is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-users-in-specific-domains-from-joining-meetings-and-webinars

## Description

Users authenticated with specified domains are prevented from joining meetings or webinars that you host. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From the profile page expand the 'Account Management' section of side navigation panel. Click 'Account Settings' from the expanded section. Click the Meeting tab In the security section toggle the switch for 'Block users in specific domains from joining meetings and webinars' to off. Click enable on the pop-up that appears.
