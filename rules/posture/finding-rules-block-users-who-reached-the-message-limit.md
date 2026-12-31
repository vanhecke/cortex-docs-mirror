# Block users who reached the message limit
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000472
FType: Users who reached the message limit is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-users-who-reached-the-message-limit

## Description

Block users who have reached the message limit to prevent email abuse. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Ensure that all users have an assigned outbound anti-spam policy with the ‘Over limit action’ option set to recommended values which is “Restrict the user from sending mail”, by either updating your existing policies or creating new ones.
