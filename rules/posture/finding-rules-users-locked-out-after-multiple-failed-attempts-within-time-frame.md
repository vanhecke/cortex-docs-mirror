# Users locked out after multiple failed attempts within time frame

ID: posture/finding-rules-users-locked-out-after-multiple-failed-attempts-within-time-frame
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The amount of time the multiple incorrect password must be entered in before the user is locked out. Recommended Value: At most [ 10 ]

## Response

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Password Policy' tab. Select the suggested values for the 'Failed Login Time Window Minutes' dropdown under 'User locked out after'. Click on the 'Update' button.
