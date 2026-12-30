# Password reset - Temporary Access Pass settings - Enable and Target

ID: posture/finding-rules-password-reset-temporary-access-pass-settings-enable-and-target
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Temporary Access Pass, or TAP, is a time-limited or limited-use passcode that can be used by users for bootstrapping new accounts, account recovery, or when other auth methods are unavailable. TAP is issuable only by administrators, and is seen by the system as strong authentication. It is not usable for Self Service Password Reset. Recommended Value: Should be equal to [ TemporaryAccessPass,enabled ]

## Response

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity panel from left panel. Navigate to Protection. Navigate to Password reset. Navigate to "Authentication methods". Click on "auth methods policy ". Click on "Temporary Access Pass". Toggle the "Enable" button under "Enable and Targets" to enable. Click on "Save".
