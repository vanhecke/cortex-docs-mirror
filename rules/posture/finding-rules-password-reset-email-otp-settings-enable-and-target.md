# Password reset - Email OTP settings - Enable and Target

ID: posture/finding-rules-password-reset-email-otp-settings-enable-and-target
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Email OTP sends a code to a user's email account which is then used to authenticate. For members of a tenant, email OTP is usable only for Self-Service Password Recovery. It may also be configured to be used for sign-in by guest users. Recommended Value: Should be equal to [ Email,disabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Email OTP". Toggle the "Enable" button under "Enable and Targets" to disable. Click on "Save".
