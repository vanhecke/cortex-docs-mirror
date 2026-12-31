# Create zero-hour auto purge policies for phishing messages
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000272
FType: Create zero-hour auto purge policies for phishing messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/create-zero-hour-auto-purge-policies-for-phishing-messages

## Description

For read or unread messages that are identified as phishing after delivery, the ZAP outcome depends on the action that's configured for a Phishing email filtering verdict in the applicable anti-phishing policy. For additional information, see Zero-hour auto purge (ZAP) in Exchange Online. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Create zero-hour auto purge policies for malware”. Click on the tab titled “Implementation” for remediation instructions.
