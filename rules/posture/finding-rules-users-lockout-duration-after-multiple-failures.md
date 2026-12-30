# Users lockout duration after multiple failures

ID: posture/finding-rules-users-lockout-duration-after-multiple-failures
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The amount of time in minutes a user will be locked out of their account after entering the set number of incorrect passwords. Recommended Value: At least [ 60 ]

## Response

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Password Policy' tab. Select the suggested values for the 'Lockout Duration In Minutes' dropdown under 'User locked out after'. Click on the 'Update' button.
