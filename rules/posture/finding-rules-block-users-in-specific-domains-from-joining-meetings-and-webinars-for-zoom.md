# Block users in specific domains from joining meetings and webinars for Zoom
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000441
FType: Users in specific domains from joining meetings and webinars for Zoom is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-users-in-specific-domains-from-joining-meetings-and-webinars-for-zoom

## Description

Block users from specific domains from joining Zoom meetings and webinars to control access and enhance security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal as an admin with the privilege to edit account settings. In the navigation panel, click Account Management then Account Settings. Click the Meeting tab. Under Security, enable Block users in specific domains from joining meetings and webinars. Enter the domains that you want to block from joining meetings and webinars. Click the lock icon and then click Lock to confirm the setting. Click Save.
