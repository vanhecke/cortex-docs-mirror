# Password reset - Temporary Access Pass settings - Configure - Length
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001361
FType: Password reset - Temporary Access Pass settings - Configure - Length is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-reset-temporary-access-pass-settings-configure-length

## Description

Temporary Access Pass, or TAP, is a time-limited or limited-use passcode that can be used by users for bootstrapping new accounts, account recovery, or when other auth methods are unavailable. Learn more. TAP is issuable only by administrators, and is seen by the system as strong authentication. It is not usable for Self Service Password Reset. Recommended Value: Should be equal to [ TemporaryAccessPass,8 ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Temporary Access Pass". Click on "Configure" tab and click on "Edit". Input the recommended value under "Length (characters)". Click on "Update" and "Save".
