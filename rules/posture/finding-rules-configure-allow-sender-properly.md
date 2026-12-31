# Configure allow sender properly
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000274
FType: Allow sender properly is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/configure-allow-sender-properly

## Description

Never add your own accepted domains or common domains to the allowed domains list for Anti-spam. If these domains are allowed to bypass spam filtering, attackers will be able to easily send emails into your organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Configure allow sender properly”. Click on the tab titled “Implementation” for remediation instructions.
