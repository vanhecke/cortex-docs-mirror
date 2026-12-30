# Password reset - Hardware OATH tokens (Preview) settings - Enable and Target

ID: posture/finding-rules-password-reset-hardware-oath-tokens-preview-settings-enable-and-target
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Hardware OATH tokens are physical devices that use the OATH TOTP standard and a secret key to generate 6-digit codes used to authenticate. This policy control specifically manages the ability to register and use Hardware OATH tokens. Recommended Value: Should be equal to [ HardwareOath,enabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Hardware OATH tokens". Toggle the "Enable" button under "Enable and Targets" to enable. Click on "Save".
