# Turn on Safe Documents for Office clients. Only available with Microsoft 365 E5 or Microsoft 365 E5 Security license
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001381
FType: Safe Documents for Office clients. Only available with Microsoft 365 E5 or Microsoft 365 E5 Security license is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-safe-documents-for-office-clients-only-available-with-microsoft-365-e5-or-microsoft-365

## Description

This setting allows to set up an safe attachments policy for specific users or groups to help prevent people from opening or sharing email attachments that contain malicious content. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Attachments' option. On the 'Safe attachments' page, select 'Global settings'/gear icon from the command bar. On the 'Global settings' panel, select suggested value for 'Turn on Safe Documents for Office clients. Only available with Microsoft 365 E5 or Microsoft 365 E5 Security license'. Click on 'Save'.
