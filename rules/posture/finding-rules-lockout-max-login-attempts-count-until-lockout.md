# Lockout - Max Login Attempts count until lockout

ID: posture/finding-rules-lockout-max-login-attempts-count-until-lockout
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This is the child configuration of the above control. Can set the number value for this field. Recommended Value: Should be equal to [ 4 ]

## Response

Remediation Instructions: Login to JumpCloud Admin Portal with valid Admin credentials. Click on the 'Settings' tab from the left navbar. Navigate to 'Security' tab. Navigate to the 'Lockout' section. Update the 'failed password or failed MFA attempts (or a combination of both) until lockout' number input as the recommended value. Click 'Save' button.
