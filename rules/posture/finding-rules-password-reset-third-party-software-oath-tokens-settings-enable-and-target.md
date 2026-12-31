# Password reset - Third-party software OATH tokens settings - Enable and Target
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001363
FType: Password reset - Third-party software OATH tokens settings - Enable and Target is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-third-party-software-oath-tokens-settings-enable-and-target

## Description

Software OATH tokens are applications that use the OATH TOTP standard and a secret key to generate 6-digit codes used to authenticate. This policy control specifically manages the ability to register and use non-Microsoft software OATH tokens. Microsoft Authenticator can also generate software OATH codes and is managed in the Microsoft Authenticator section of this policy. Learn more. Software OATH token is not usable as a first-factor authentication method. Recommended Value: Should be equal to [ SoftwareOath,enabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Third-party software OATH tokens". Toggle the "Enable" button under "Enable and Targets" to enable. Click on "Save".
