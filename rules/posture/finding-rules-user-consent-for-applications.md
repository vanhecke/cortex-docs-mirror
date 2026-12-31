# User consent for applications
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001313
FType: User consent for applications is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-consent-for-applications

## Description

This setting will configure whether users are allowed to consent for applications to access users' organization's data. Recommended Value: Should be equal to [ Do not allow user consent ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'Enterprise applications' from left menu. Click on 'Consent and permissions' under 'security' section from left menu. Select the suggested value for 'User consent for applications'. Click on save button.
