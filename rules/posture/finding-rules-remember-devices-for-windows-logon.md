# Remember devices for Windows Logon

ID: posture/finding-rules-remember-devices-for-windows-logon
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Applies "remember me" settings for Duo-protected Windows login. Offers a balance between convenience and security. Can be set by group or user policy. Helps reduce repeated MFA prompts. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. Navigate to Remembered Devices for Windows Logon. Do not enable the option to remember devices for Windows Logon.
