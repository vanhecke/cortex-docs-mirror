# Add a watermark when viewing a shared screen
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002411
FType: Add a watermark when viewing a shared screen is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/add-a-watermark-when-viewing-a-shared-screen

## Description

Add a watermark when viewing a shared screen. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal as an admin. Go to Account Management > Account Settings. Click the Security tab. Find the setting "Only authenticated users can join meetings" and ensure it is enabled. Go to the Meeting tab. Under the Schedule Meeting section, find the setting "Add watermark" and enable it. This will make the watermark option available when scheduling meetings.
