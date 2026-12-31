# Allow webinar attendees can dial in through the account's Toll-free and Fee-based Toll Call phone numbers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002326
FType: Allow webinar attendees can dial in through the account's Toll-free and Fee-based Toll Call phone numbers is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-webinar-attendees-can-dial-in-through-the-account-s-toll-free-and-fee-based-toll-call

## Description

Whether webinar attendees can dial in through the account's Toll-free and Fee-based Toll Call phone numbers. This feature is only available with version 5.2.2 or later. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Login to Zoom web portal: Sign in as an administrator with permission to edit account settings. Access Account Settings: Go to "Account Management" then "Account Settings". Navigate to Audio Conferencing: Select the "Audio Conferencing" tab. Toggle Toll-free option: Find the "Toll-free and Fee-based Toll Call" toggle and switch it to your desired setting.
