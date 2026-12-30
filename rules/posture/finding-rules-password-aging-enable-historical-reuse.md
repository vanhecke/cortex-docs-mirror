# Password Aging - Enable Historical Reuse

ID: posture/finding-rules-password-aging-enable-historical-reuse
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure the password expiration and most recent password matching conditions. Can check/uncheck this field. This control will be enabled/disabled based on the selection. - most recent passwords cannot match each other (limit historical reuse). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Password Aging' section. Update the 'most recent password cannot match each other' checkbox as the recommended value. Click 'Save' button.
