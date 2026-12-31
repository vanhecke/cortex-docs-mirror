# Turn on Safe Documents for malicious content
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000270
FType: Safe Documents for malicious content is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-safe-documents-for-malicious-content

## Description

Safe Documents uses Microsoft Defender for Endpoint to scan documents and files for malicious content. To keep you protected, Safe Documents sends files to the Defender for Endpoint cloud for analysis. Files sent by Safe Documents are not retained in Defender for Endpoint beyond the time needed for analysis (typically, less than 24 hours). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Turning on Safe Documents for malicious content”. Click on the tab titled “Implementation” for remediation instructions.
