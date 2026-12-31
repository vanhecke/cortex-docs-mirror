# Send email notification when meeting recording is deleted
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: RINGCENTRAL_ACCOUNT
FID: 160002785
FType: Send email notification when meeting recording is deleted is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/send-email-notification-when-meeting-recording-is-deleted

## Description

This setting sends email notifications when a meeting recording is deleted. So that admin can know when the recording is getting deleted. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Meetings' in the menu bar. Click on 'Meeting Settings'. Navigate to the 'Email Notifications' section. Toggle the 'Send email notification when meeting recording is deleted' to the suggested value.
