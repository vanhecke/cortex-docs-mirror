# Lockout - Enable Reset Lockout Counter

ID: posture/finding-rules-lockout-enable-reset-lockout-counter
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This is the child configuration of the above configuration maxLoginAttempts. Can check/uncheck this field. This control will be enabled/disabled based on the selection and the selection of the parent configuration. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to 'Lockout' section. Update the 'minutes until failed password attempts counter is automatically reset' checkbox as the recommended value. Click 'Save' button.
