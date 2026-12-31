# Turn on Safe Attachments in block mode
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000275
FType: Safe Attachments in block mode is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-safe-attachments-in-block-mode

## Description

Safe Attachments in block mode prevents messages with detected malware attachments from being delivered. These messages are quarantined and only admins (not regular users) can review, release, or delete them. This will also automatically block future malware attachments. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Turning on Safe Attachments in block mode”. Click on the tab titled “Implementation” for remediation instructions.
