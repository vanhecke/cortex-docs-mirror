# Password reset - QR code (Preview) settings - Enable and Target
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001370
FType: Password reset - QR code (Preview) settings - Enable and Target is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-qr-code-preview-settings-enable-and-target

## Description

QR code authentication is a simple and fast authentication method for frontline workers. To use it, you need both a QR code and PIN. Recommended Value: Should be equal to [ QRCodePin,disabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "QR code (Preview)". Toggle the "Enable" button under "Enable and Targets" to disable. Click on "Save".
