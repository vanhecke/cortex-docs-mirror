# Password reset - QR code (Preview) settings - Enable and Target

ID: posture/finding-rules-password-reset-qr-code-preview-settings-enable-and-target
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

QR code authentication is a simple and fast authentication method for frontline workers. To use it, you need both a QR code and PIN. Recommended Value: Should be equal to [ QRCodePin,disabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "QR code (Preview)". Toggle the "Enable" button under "Enable and Targets" to disable. Click on "Save".
