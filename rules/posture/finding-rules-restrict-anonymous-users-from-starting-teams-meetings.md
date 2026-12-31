# Restrict anonymous users from starting Teams meetings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000264
FType: Anonymous users from starting Teams meetings is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-anonymous-users-from-starting-teams-meetings

## Description

If anonymous users are allowed to start meetings they can admit any users from the lobbies authenticated or otherwise. Anonymous users haven’t been authenticated which can increase the risk of data leakage. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Restrict anonymous users from starting Teams meetings”. Click on the tab titled “Implementation” for remediation instructions.
