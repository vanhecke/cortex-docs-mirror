# Enforce end to end encryption in all Zoom meetings for Zoom
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000442
FType: End to end encryption in all Zoom meetings for Zoom is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-end-to-end-encryption-in-all-zoom-meetings-for-zoom

## Description

Enforce end-to-end encryption in all Zoom meetings to ensure secure communication. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal as an admin with the privilege to edit account settings. In the navigation panel, click Account Management then Account Settings. Click the Meeting tab. Under Security, enable Allow use of end-to-end encryption and then click Turn On to verify the change. For making this setting mandatory for all users in your account, click the lock icon, and then click Lock to confirm the setting. Under Security, choose the Default encryption type. Click Save.
