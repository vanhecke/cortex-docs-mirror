# Password reset - Certificate-based authentication settings - Configure - Certificate revocation list (CRL) validation
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001368
FType: Password reset - Certificate-based authentication settings - Configure - Certificate revocation list (CRL) validation is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-certificate-based-authentication-settings-configure-certificate-revocation

## Description

This setting requires a CRL check for every certificate authority (CA). If the CRL distribution point is empty or not configured for your CAs, the authentication will fail. You can exempt certificate authorities from the CRL validation requirement. Recommended Value: Should be equal to [ X509Certificate,enabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Certificate-based authentication". Click on "Configure" tab. Check "Require CRL validation (recommended)" checkbox. Click on "Save".
