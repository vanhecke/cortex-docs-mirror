# Restrict anonymous users from joining Teams meetings
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000263
FType: Anonymous users from joining Teams meetings is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-anonymous-users-from-joining-teams-meetings

## Description

By restricting anonymous users from joining Microsoft Teams meetings you have full control over meeting access. Anonymous users may not be from your organization and could have joined for malicious purposes such as gaining information about your organization through conversations. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Restrict anonymous users from joining Teams meetings”. Click on the tab titled “Implementation” for remediation instructions.
