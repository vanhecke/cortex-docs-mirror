# Password reset - Certificate-based authentication settings - Configure - Issuer Hints
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001369
FType: Password reset - Certificate-based authentication settings - Configure - Issuer Hints is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-certificate-based-authentication-settings-configure-issuer-hints

## Description

Enable issuer hints to show only the valid certificates in the certificate picker during authentication. Recommended Value: Should be equal to [ X509Certificate,enabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Certificate-based authentication". Click on "Configure" tab. Check "Issuer Hints" checkbox. Click on "Save".
