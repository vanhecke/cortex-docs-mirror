# Password reset - Passkey (FIDO2) settings - Enforce key restrictions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001351
FType: Password reset - Passkey (FIDO2) settings - Enforce key restrictions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-passkey-fido2-settings-enforce-key-restrictions

## Description

Passkeys are a phishing-resistant, standards-based passwordless authentication method available from a variety of vendors. Learn more. Passkeys are not usable in the Self-Service Password Reset flow. Recommended Value: Should be equal to [ Fido2,true ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Passkey (FIDO2)". Click on "Configure" tab. Click on "Yes" against "Enforce key restrictions" under Key restriction policy. Click on "Save".
