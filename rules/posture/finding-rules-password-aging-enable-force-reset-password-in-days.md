# Password Aging - Enable Force Reset Password (in days)

ID: posture/finding-rules-password-aging-enable-force-reset-password-in-days
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure the days prior to password expiration. This is the child configuration of the above control. Can check/uncheck this field. This control will be enabled/disabled based on the selection. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Aging' section. Update the 'days prior to password expiration, require password reset at login' checkbox as the recommended value. Click 'Save' button.
