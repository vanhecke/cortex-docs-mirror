# Password reset - Microsoft Authenticator settings - Allow use of Microsoft Authenticator OTP

ID: posture/finding-rules-password-reset-microsoft-authenticator-settings-allow-use-of-microsoft-authenticator-otp
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The Microsoft Authenticator app is a flagship authentication method, usable in passwordless or simple push notification approval modes. The app is free to download and use on Android/iOS mobile devices. Recommended Value: Should be equal to [ MicrosoftAuthenticator,true ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Microsoft Authenticator". Click on "Configure" tab. Click on "Yes" against "Allow use of Microsoft Authenticator OTP" under General. Click on "Save".
