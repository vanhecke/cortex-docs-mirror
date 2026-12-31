# Password reset - Email OTP settings - Configure - Allow external users to use email OTP
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001365
FType: Password reset - Email OTP settings - Configure - Allow external users to use email OTP is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-email-otp-settings-configure-allow-external-users-to-use-email-otp

## Description

Email OTP sends a code to a user's email account which is then used to authenticate. For members of a tenant, email OTP is usable only for Self-Service Password Recovery. It may also be configured to be used for sign-in by guest users. Recommended Value: Should be equal to [ Email,disabled ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Email OTP". Click on "Configure" tab and click on "Disabled" under "Allow external users to use email OTP". Click on "Save".
