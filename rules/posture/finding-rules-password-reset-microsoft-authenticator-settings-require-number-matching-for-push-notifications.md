# Password reset - Microsoft Authenticator settings - Require number matching for push notifications

ID: posture/finding-rules-password-reset-microsoft-authenticator-settings-require-number-matching-for-push-notifications
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This feature has been enabled for all users of the Microsoft Authenticator. Recommended Value: Should be equal to [ enabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Microsoft Authenticator". Click on "Configure" tab. Select "Enabled" from dropdown "Require number matching for push notifications". Click on "Save".
