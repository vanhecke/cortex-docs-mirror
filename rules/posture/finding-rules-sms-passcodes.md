# SMS Passcodes

ID: posture/finding-rules-sms-passcodes
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Codes sent via text; vulnerable to SIM swapping and interception, so disabled for better security. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Navigate to Users > Administrators > Administrator Login Settings. Locate SMS Passcodes and ensure it is unchecked/disabled. Click Save.
