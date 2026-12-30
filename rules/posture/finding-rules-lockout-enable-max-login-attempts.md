# Lockout - Enable Max Login Attempts

ID: posture/finding-rules-lockout-enable-max-login-attempts
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Failed password or failed MFA attempts (or a combination of both) until lockout config. Can check/uncheck this field. This control will be enabled/disabled based on the selection. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Lockout' section. Update the 'failed password or failed MFA attempts (or a combination of both) until lockout' checkbox as the recommended value. Click 'Save' button.
