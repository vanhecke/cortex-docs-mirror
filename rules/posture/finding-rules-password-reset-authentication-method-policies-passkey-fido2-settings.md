# Password reset - Authentication method policies - Passkey (FIDO2) settings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001348
FType: Password reset - Authentication method policies - Passkey (FIDO2) settings is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-authentication-method-policies-passkey-fido2-settings

## Description

Passkeys are a phishing-resistant, standards-based passwordless authentication method available from a variety of vendors. Learn more. Passkeys are not usable in the Self-Service Password Reset flow. Recommended Value: Should be equal to [ Fido2,enabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Passkey (FIDO2)". Toggle the "Enable" button under "Enable and Targets" to enable. Click on "Save".
