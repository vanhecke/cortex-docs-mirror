# Restrict users who are automatically admitted to Teams meetings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000265
FType: Users who are automatically admitted to Teams meetings is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-users-who-are-automatically-admitted-to-teams-meetings

## Description

Users who aren’t invited to a meeting shouldn’t be let in automatically because it increases the risk of data leaks, inappropriate content being shared or malicious actors joining. If only invited users are automatically admitted then users who weren’t invited will be sent to a meeting lobby. The host can then decide whether or not to let them in. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Only invited users should be automatically admitted to Teams meetings”. Click on the tab titled “Implementation” for remediation instructions.
