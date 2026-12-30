# Password Configurations - RADIUS Server: Password Expiration

ID: posture/finding-rules-password-configurations-radius-server-password-expiration
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Settings that control what happens to a user's connected resource accounts when they are locked out or their password expires. Recommended Value: Should be equal to [ Maintain users ]

## Response

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Configurations' section. Update the 'Password Expiration' radio as the recommended value for all theRADIUS Servers. Click 'Save' button.
